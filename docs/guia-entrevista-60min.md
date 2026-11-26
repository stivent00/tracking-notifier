# Guía de exposición — entrevista técnica 60 min

> Documento de oratoria y demo. No reemplaza el README ni el ADR: es el **guion** para
> repartir la hora, qué decir, qué archivo abrir y cómo mostrar resultados (Postman, consola, BD).

## Frase de apertura (memorízala)

> Construí un servicio multi-tenant que recibe eventos de guías de transporte, valida la
> secuencia de estados y la idempotencia, y en la misma transacción deja la notificación
> pendiente. Un worker la entrega al webhook del cliente con reintentos y firma HMAC, sin
> bloquear el POST.

Stack: NestJS · TypeScript · PostgreSQL · TypeORM · Docker Compose · Jest + Testcontainers.

---

## Agenda sugerida

| Min    | Bloque            | Qué haces                         | Qué proyectas                    |
| ------ | ----------------- | --------------------------------- | -------------------------------- |
| 0–3    | Apertura          | Historia + agenda                 | Frase / diagrama mental          |
| 3–10   | Problema y promesa| Riesgo, garantías y no-garantías  | Diagrama outbox                  |
| 10–26  | Decisiones        | Arquitectura + 5 decisiones clave | ADR + 2–3 archivos               |
| 26–32  | Código            | Señalar puntos calientes          | IDE (pocas pestañas)             |
| 32–46  | Demo              | Flujo feliz + fallo + BD          | Postman + psql/TablePlus         |
| 46–55  | Interacción       | Preguntas / cambio en vivo        | IDE limpio                       |
| 55–60  | Cierre            | Límites y siguientes pasos        | README opcionales                |

**Regla de oro:** si se alarga el debate, recorta el recorrido de código — **no** la demo.

---

## 1. El problema (3–7 min)

### En humano

Varios clientes (tenants) envían cambios de estado de un paquete. Hay que guardarlos bien y
avisarles por webhook. Si guardas y luego llamas, puedes quedar a medias (evento sin aviso o
aviso sin evento). Si llamas dentro del POST, un webhook lento tumba la API.

### Diagrama mental (20 s en pizarra)

```
POST /eventos  →  [ TX: evento + guía + notif PENDIENTE ]  →  201
                          │
                          ▼
                   Worker (SKIP LOCKED)
                          │
                          ▼
                   Webhook cliente + HMAC
```

---

## 2. Promesa del sistema (7–10 min)

**Garantiza**

- Transiciones legales y orden por `fechaEvento`
- Idempotencia (200 replay vs 409 conflicto)
- Aislamiento por tenant
- Outbox que sobrevive reinicios
- Reintentos con tope → `FALLIDA` observable
- Firma HMAC verificable

**No garantiza** (dilo con naturalidad)

- Exactly-once hacia el cliente (es **at-least-once**; dedup con `X-Event-Id`)
- Orden de entrega entre eventos de una guía
- Secreto cifrado en reposo
- OpenTelemetry (opcional omitido a propósito)

---

## 3. Arquitectura hexagonal (10–15 min)

| Capa              | Responsabilidad              | Ejemplo                                      |
| ----------------- | ---------------------------- | -------------------------------------------- |
| `domain/`         | Reglas puras                 | `estado-guia`, `Guia.aplicar`                |
| `application/`    | Casos de uso + puertos       | `RegistrarEvento`, `DespacharNotificaciones` |
| `infrastructure/` | HTTP, Postgres, fetch, logs  | controllers, repos, sender                   |
| `app.module.ts`   | Composition root             | `useFactory` + tokens `Symbol`               |

**Frase:** la frontera no es disciplina: `eslint.config.mjs` (`no-restricted-imports`) falla si
el dominio importa TypeORM. Las unitarias de dominio corren sin base de datos.

---

## 4. Decisión central: outbox (15–20 min)

| | |
| --- | --- |
| **Problema** | BD + HTTP separados → inconsistencia o bloqueo |
| **Decisión** | Misma TX: evento + guía + notificación `PENDIENTE` |
| **Consecuencia** | Worker entrega después; at-least-once |

Alternativas descartadas (ver `docs/adr-001.md`): llamada síncrona, cola externa como segunda
fuente de verdad, LISTEN/NOTIFY sin persistir la intención.

**30 s de código:** final de `registrar-evento.ts` → `reclamarLote` (SKIP LOCKED) → test de
supervivencia a reinicio.

---

## 5. Otras decisiones (20–26 min)

Núcleo a profundizar: **outbox + idempotencia + worker**. El resto en tabla verbal.

| Tema          | Mecanismo                                      | Frase corta                          |
| ------------- | ---------------------------------------------- | ------------------------------------ |
| Idempotencia  | PK + `ON CONFLICT` + `mismoContenido`          | Replay 200; distinto contenido 409   |
| Concurrencia  | `FOR UPDATE` en la guía                        | Serializa eventos de la misma guía   |
| Worker        | `SKIP LOCKED` + lease                          | Varias instancias sin pisarse        |
| Reintentos    | Full jitter, máx 5, timeout 5 s                | Evita thundering herd → `FALLIDA`    |
| Tenants       | Header + claves compuestas                     | Ajeno = 404                          |
| HMAC          | `sha256(timestamp.body)`, secreto por tenant   | Integridad + autenticidad            |
| Errores       | RFC 7807 `problem+json`                        | Un solo filtro global                |

---

## 6. Recorrido de código (26–32 min)

Antes de abrir un archivo: «Aquí vive la regla X.» Tras 3–4 frases: «¿Bajo al detalle o demo?»

| # | Archivo | Señalar | Evitar |
| - | ------- | ------- | ------ |
| 1 | `domain/estado-guia.ts` | Tabla `TRANSICIONES` | Recorrer todos los specs |
| 2 | `application/use-cases/registrar-evento.ts` | Pre-check → lock → insert → outbox | Leer línea por línea |
| 3 | `…/typeorm-notificacion.repository.ts` | SKIP LOCKED + lease | Explicar TypeORM entero |
| 4 | `infrastructure/webhook/fetch-webhook-sender.ts` | Headers + `firmar()` | Crypto a fondo |
| 5 | `app.module.ts` | `useFactory` / tokens | Listar todos los providers |

---

## 7. Demo en vivo (32–46 min)

### Antes de compartir pantalla

1. `docker compose up --build --wait`
2. Postman (o terminal con `api()` del README)
3. `psql` o TablePlus/DBeaver conectado
4. Pestaña `http://localhost:8088/docs`
5. Tenant: `demo-entrevista`

### Arco narrativo

A. `PUT /webhook` → secreto una vez  
B. `CREADA` → **201** → ver BD  
C. Mismo POST → **200** + `Idempotent-Replayed`  
D. `EN_RUTA` → historial  
E. Webhook `/fail` → `FALLIDA` + intentos  
F. (Opcional) OpenAPI `/docs`

**Si algo falla:** no depurar 5 minutos. «La misma ruta está en el test X» → mostrar verde → seguir.

### Postman

**Base URL:** `http://localhost:8088`  
**Headers:** `Content-Type: application/json` · `X-Tenant-Id: demo-entrevista`

| Paso | Request | Body / notas | Esperado |
| ---- | ------- | ------------ | -------- |
| 1 | `PUT /webhook` | `{"url":"http://webhook-receiver:9000/hook"}` | 200 + secreto |
| 2 | `POST /guias/GUIA-DEMO/eventos` | ver body abajo | 201 |
| 3 | mismo POST | replay | 200 + header |
| 4 | otro `eventId`, `EN_RUTA`, fecha posterior | | 201 |
| 5 | `GET /guias/GUIA-DEMO` | | historial |
| 6 | `PUT /webhook` | url `…/fail` | mismo secreto |
| 7 | nuevo evento + `GET /notificaciones` | | `FALLIDA` |

Body ejemplo:

```json
{
  "eventId": "11111111-1111-4111-8111-111111111111",
  "estado": "CREADA",
  "fechaEvento": "2026-01-15T14:00:00Z",
  "observacion": "Demo entrevista"
}
```

Receptor: `http://localhost:9099/received`.

### Base de datos

Consola (sin publicar puerto):

```bash
docker compose exec db psql -U tracking -d tracking
```

TablePlus/DBeaver: añade `ports: ["5432:5432"]` al servicio `db`, reinicia, conecta con
user `tracking` / password `tracking-local-dev` / db `tracking`.

Consultas a proyectar:

```sql
SELECT numero_guia, estado_actual FROM guias;
SELECT event_id, estado, secuencia FROM eventos_guia;
SELECT event_id, estado, intentos FROM notificaciones;
SELECT event_id, estado, intentos, ultimo_error
  FROM notificaciones WHERE estado = 'FALLIDA';
```

**No proyectes la columna `secreto`.**

### Narración fija

Status HTTP → side-effect en BD → (si aplica) receptor. Siempre el mismo orden.

---

## 8. Cambio en vivo (48–55 min)

**Patrón:** dominio + test → puerto/repo → caso de uso → HTTP → `app.module` → ¿migración?

| Pedido probable | Archivos clave | Trampa |
| --------------- | -------------- | ------ |
| Estado `EXTRAVIADA` | `estado-guia.ts` + migración CHECK | Sin migración → 500 |
| `POST …/reenviar` FALLIDA | `reencolar` + `buscar` + controller | 404 cross-tenant; 409 si no FALLIDA |
| Cambiar reintentos | env `WEBHOOK_*` o `politica-reintentos.ts` | Actualizar el spec |

Si no ensayaste el pedido: diseña 60 s → pregunta «¿lo implemento?» → empieza por el test que fallaría.

---

## 9. Cierre (55–60 min)

> Dejé un servicio ejecutable con compose, pruebas unitarias e integración contra Postgres real,
> CI, OpenAPI y HMAC. La decisión estructural es el outbox. Con más tiempo: OpenTelemetry, cifrado
> del secreto y reenvío manual de `FALLIDA`.

Listo para profundizar: outbox vs cola, at-least-once, idempotencia concurrente, SKIP LOCKED,
fronteras hexagonales.

---

## Cheat sheet (30 s)

Multi-tenant recibe eventos, valida máquina de estados e idempotencia por `eventId`. En una
transacción escribe evento, guía y outbox. Un worker con SKIP LOCKED entrega webhooks firmados
con HMAC, con full jitter, hasta `FALLIDA`. Dominio aislado por ESLint; pruebas difíciles contra
Postgres real.

Si te trabas: vuelve a la **promesa del sistema** y habla desde garantías, no desde nombres de clases.
