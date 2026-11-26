# tracking-notifier

**Servicio de eventos de guías con notificaciones confiables**  
Sesión técnica · 60 minutos

---

## En una frase

API multi-tenant que registra eventos de guías de transporte, mantiene un historial consistente y notifica a cada cliente mediante webhooks firmados, sin acoplar la latencia del receptor al alta del evento.

El evento y la intención de notificar se persisten de forma **atómica**; un worker entrega el webhook de manera **asíncrona** con reintentos, firma HMAC y semántica **at-least-once**.

**Stack:** NestJS · TypeScript · PostgreSQL · TypeORM · Docker Compose · Jest / Testcontainers · OpenAPI · CI

---

## Agenda

| Minutos | Bloque              | Contenido                                              |
| ------- | ------------------- | ------------------------------------------------------ |
| 0–10    | Contexto            | Problema, alcance y garantías del sistema              |
| 10–26   | Diseño              | Arquitectura, outbox y decisiones clave                |
| 26–32   | Implementación      | Puntos relevantes del código                           |
| 32–46   | Demostración        | Flujo feliz, idempotencia, fallo y base de datos       |
| 46–55   | Calidad y evolución | Pruebas, CI y cambios acotados                         |
| 55–60   | Cierre              | Límites, siguientes pasos y preguntas                  |

---

## 1. Problema y alcance

### Necesidad

Varios clientes comparten el mismo despliegue (**multi-tenant**) y publican cambios de estado de una guía: creada, en ruta, entregada o devuelta. Cada cliente debe recibir un webhook confiable cuando se acepta un evento, sin que un receptor lento o caído bloquee el registro.

### Alcance entregado

- Alta de eventos e historial por guía
- Máquina de estados y orden temporal
- Idempotencia por `eventId`
- Outbox + worker con reintentos y estado `FALLIDA`
- Aislamiento por tenant y errores RFC 7807
- OpenAPI, CI y firma HMAC (opcionales del reto)

### Flujo lógico

```
POST /eventos  →  [ TX: evento + guía + notif PENDIENTE ]  →  201
                              │
                              ▼
                       Worker (SKIP LOCKED)
                              │
                              ▼
                       Webhook del cliente + HMAC
```

---

## 2. Garantías del sistema

### Incluye

- Transiciones legales y rechazo de eventos fuera de orden
- Idempotencia: replay idéntico (200) vs conflicto de contenido (409)
- Aislamiento estricto por tenant
- Outbox que sobrevive reinicios del proceso
- Reintentos acotados hasta `FALLIDA` observable
- Integridad del webhook mediante HMAC-SHA256

### Fuera de alcance (consciente)

- Exactly-once de extremo a extremo
- Orden de entrega entre eventos de una misma guía
- Cifrado del secreto HMAC en reposo
- OpenTelemetry / métricas distribuidas

**Contrato:** el evento y la intención de notificar nacen en la misma transacción. La entrega es asíncrona y at-least-once; el cliente puede deduplicar con `X-Event-Id`.

---

## 3. Arquitectura

| Capa              | Responsabilidad                         | Ejemplos                                      |
| ----------------- | --------------------------------------- | --------------------------------------------- |
| `domain/`         | Reglas de negocio puras, sin framework  | `EstadoGuia`, `Guia`, `PoliticaReintentos`    |
| `application/`    | Casos de uso y puertos                  | `RegistrarEvento`, `DespacharNotificaciones`  |
| `infrastructure/` | Adaptadores HTTP, Postgres, fetch, worker | Controllers, repos TypeORM, sender          |
| `app.module.ts`   | Composition root                        | `useFactory` y tokens `Symbol`                |

La separación hexagonal se refuerza con ESLint (`no-restricted-imports`): el dominio y la aplicación no pueden importar NestJS, TypeORM ni Express. El dominio queda testeable sin base de datos ni contenedor HTTP.

---

## 4. Outbox transaccional

| | |
| --- | --- |
| **Riesgo** | Persistir el evento y llamar al webhook en pasos separados abre inconsistencias o acopla la API a la latencia del cliente |
| **Decisión** | En una sola transacción: evento + actualización de guía + notificación `PENDIENTE` |
| **Efecto** | El worker entrega fuera de la TX; semántica at-least-once; deduplicación vía `X-Event-Id` |

**Alternativas evaluadas** (`docs/adr-001.md`): llamada síncrona en el POST; cola externa (Redis/Rabbit) como segunda fuente de verdad; LISTEN/NOTIFY sin materializar la intención. Se priorizó atomicidad con una sola base de datos operativa.

---

## 5. Decisiones de diseño

| Tema         | Mecanismo                                                         | Resultado observable                          |
| ------------ | ----------------------------------------------------------------- | --------------------------------------------- |
| Idempotencia | PK `(tenant, eventId)` + `ON CONFLICT` + comparación de contenido | 200 replay · 409 si el contenido diverge      |
| Concurrencia | `SELECT … FOR UPDATE` sobre la guía                               | Serializa eventos de la misma guía            |
| Worker       | `FOR UPDATE SKIP LOCKED` + lease                                  | Varias instancias sin solapamiento            |
| Reintentos   | Backoff exponencial con full jitter · máx. 5 · timeout 5 s        | `FALLIDA` con `ultimoError` / `ultimoStatus`  |
| Multi-tenant | `X-Tenant-Id` + claves compuestas                                 | Recurso ajeno responde 404                    |
| HMAC         | `sha256(timestamp.body)` · secreto por tenant                     | `X-Signature` + `X-Signature-Timestamp`       |
| Errores      | RFC 7807 `application/problem+json`                               | Filtro global único y códigos estables        |

---

## 6. Puntos relevantes del código

| Área               | Ubicación                                              | Qué concentra                          |
| ------------------ | ------------------------------------------------------ | -------------------------------------- |
| Máquina de estados | `src/domain/estado-guia.ts`                            | Transiciones permitidas y terminales   |
| Alta de evento     | `src/application/use-cases/registrar-evento.ts`        | Idempotencia, bloqueo y outbox         |
| Reclamo del worker | `…/typeorm-notificacion.repository.ts`                 | `SKIP LOCKED` y lease                  |
| Entrega firmada    | `src/infrastructure/webhook/fetch-webhook-sender.ts`   | Timeout, headers y HMAC                |
| Composition root   | `src/app.module.ts`                                    | Cableado de puertos y casos de uso     |

Convención: vocabulario de negocio en español (`Guia`, `Notificacion`); infraestructura y términos técnicos en inglés.

---

## 7. Demostración

### Entorno

- `docker compose up --build --wait`
- API: `http://localhost:8088`
- OpenAPI: `/docs`
- Receptor de prueba: `http://localhost:9099`
- Header de tenant: `X-Tenant-Id`

### Secuencia

1. Configurar webhook del tenant  
2. Registrar `CREADA` → **201**  
3. Reenviar el mismo evento → **200** (replay idempotente)  
4. Registrar `EN_RUTA` → historial  
5. Apuntar el webhook a `/fail` → notificación `FALLIDA`  
6. Contrastar filas en PostgreSQL  

### Evidencia en base de datos

| Momento        | Tablas / filtro                         | Qué evidencia                    |
| -------------- | --------------------------------------- | -------------------------------- |
| Tras el alta   | `guias`, `eventos_guia`                 | Estado e historial persistidos   |
| Tras la entrega| `notificaciones` (`ENVIADA`)            | Outbox drenado                   |
| Tras `/fail`   | `notificaciones` (`FALLIDA`)            | Intentos agotados y último error |

```bash
docker compose exec db psql -U tracking -d tracking
```

Clientes gráficos (TablePlus, DBeaver, etc.) pueden conectarse publicando el puerto `5432` del servicio `db` (`tracking` / `tracking-local-dev` / base `tracking`).

Ejemplo de cuerpo para el alta:

```json
{
  "eventId": "11111111-1111-4111-8111-111111111111",
  "estado": "CREADA",
  "fechaEvento": "2026-01-15T14:00:00Z",
  "observacion": "Demo"
}
```

---

## 8. Pruebas y calidad

| Nivel         | Enfoque                     | Cobertura (ejemplos)                                      |
| ------------- | --------------------------- | --------------------------------------------------------- |
| Unitario      | Sin framework ni BD         | Transiciones, reintentos, validación de URL               |
| Casos de uso  | Fakes en memoria            | Despacho, lease, políticas                                |
| Integración   | Testcontainers / Postgres   | Idempotencia concurrente, SKIP LOCKED, HMAC, reinicio     |

CI: lint · format · typecheck · tests · smoke de Compose.  
Comando: `npm test`.

---

## 9. Evolución natural del diseño

| Cambio                                      | Superficie principal                | Consideración                                      |
| ------------------------------------------- | ----------------------------------- | -------------------------------------------------- |
| Nuevo estado (p. ej. `EXTRAVIADA`)          | Dominio + migración de CHECK        | La restricción SQL refuerza la máquina de estados  |
| Reencolar una notificación `FALLIDA`        | Dominio + caso de uso + endpoint    | Vuelve a `PENDIENTE` con contador en cero          |
| Ajustar política de reintentos              | Variables `WEBHOOK_*` o dominio     | Misma semántica de outbox                          |

Orden habitual de cambio: regla de dominio y su prueba → puerto/adaptador → caso de uso → HTTP → composition root → migración si el esquema cambia.

---

## 10. Resumen

**tracking-notifier** registra eventos de guías con reglas de dominio explícitas, idempotencia y aislamiento multi-tenant. La decisión estructural es el **outbox transaccional**: la API no depende de la disponibilidad del webhook, y el worker entrega con reintentos, HMAC y estado `FALLIDA` cuando se agotan los intentos.

### Entregado

- Compose ejecutable de extremo a extremo  
- Pruebas unitarias e integración contra Postgres  
- CI, OpenAPI y firma HMAC  
- ADR del outbox y README operativo  

### Siguientes pasos naturales

- OpenTelemetry (métricas y trazas)  
- Cifrado del secreto en reposo  
- Reenvío manual / DLQ operativa  
- Política de retención del outbox  

### Espacio para preguntas

Temas frecuentes: outbox frente a cola externa, at-least-once, idempotencia concurrente, `SKIP LOCKED` y fronteras hexagonales.
