# Kafka en VidaSalud: decisiones de diseño

## Por qué Kafka además de RabbitMQ

| | RabbitMQ (EP3) | Kafka (EP5) |
| --- | --- | --- |
| Qué transporta | Comandos: "envía este correo", "emite este ticket" | Hechos: "la atención 42 pasó a CONFIRMADA" |
| Consumidores | Uno por cola (notify) | Muchos grupos independientes (report, audit, los que vengan) |
| Después de consumir | El mensaje desaparece (ACK) | El evento queda retenido 7 días y se puede releer (reset de offsets) |
| Fallas | DLQ por cola | DLT por consumidor |

appointments no cambió su integración con RabbitMQ: el mismo evento de dominio
(`AtencionEstadoCambiadoEvent`, después del commit) lo escuchan dos adaptadores independientes,
`messaging/NotificacionListener` (RabbitMQ) y `messaging/kafka/EventosAtencionListener` (Kafka); `ArquitecturaTest`
comprueba que no dependen uno del otro. Si Kafka está caído,
la petición HTTP y los correos siguen funcionando: el publicador de Kafka registra el error y no lo propaga.

## Topología

```
appointments ──(clave atencionId)──▶ appointments.events (3 particiones, RF 3)
                                       │                  │
                     grupo report-kpis         grupo vidasalud-audit
                                       ▼                  ▼
                              ms-vidasalud-report   ms-vidasalud-audit ──(clave atencionId)──▶ audit.timeline
                              (KPIs en Oracle)                                                  │
                                                                           grupo vidasalud-audit-timeline
                                                                                                ▼
                                                                                 ms-vidasalud-audit (AUD_EVENTO)
```

- **3 particiones**: el paralelismo máximo de un grupo; `concurrency: 3` da un hilo por partición. Con dos
  instancias de report (`docker compose up -d --scale report=2`) Kafka reparte las 3 particiones entre ellas
  (asignador `CooperativeStickyAssignor`: el rebalanceo no detiene a todos los consumidores).
- **3 réplicas + `min.insync.replicas=2` + `acks=all`**: se puede perder 1 broker sin perder escrituras confirmadas.
- **`appointments.events` con `delete` y 7 días**: alcanza para reconstruir la reportería ante una falla
  (detalle en [Retención](#retención-cuánto-tiempo-guarda-kafka-los-eventos)).
- **`audit.timeline` con `compact,delete` y 30 días**: la clave es el `atencionId`; la compactación conserva la
  última entrada de cada atención y `delete` evita que el tópico crezca para siempre. El historial completo vive
  en Oracle (`AUD_EVENTO`, una fila por `eventId`, que además descarta los duplicados).
- **DLT por consumidor** (`<tópico>.<consumidor>.DLT`): si report falla con un evento, audit no se entera y viceversa.
- **Grupos distintos para report y audit**: los dos reciben todos los eventos (publish-subscribe). Dentro de un
  grupo, cada partición la lee una sola instancia (balanceo de carga).
- **`vidasalud-audit-timeline` separado de `vidasalud-audit`**: permite reprocesar el timeline hacia Oracle
  (reset de offsets) sin volver a leer `appointments.events`.

## Retención: cuánto tiempo guarda Kafka los eventos

En RabbitMQ un mensaje desaparece cuando el consumidor hace ACK. En Kafka no: el evento queda escrito en el log
del tópico **haya sido leído o no**, y solo se borra cuando vence su retención. Leer un evento no lo borra; cada
consumer group solo mueve su propio offset.

| Tópico | `retention.ms` | Equivale a | Por qué ese valor |
| --- | --- | --- | --- |
| `appointments.events` | `604800000` | 7 días | Ventana para reconstruir los KPIs de report o reprocesar audit después de una falla. Cubre un fin de semana largo con un consumidor caído y sigue siendo barato en disco |
| `audit.timeline` | `2592000000` | 30 días | Es un tópico intermedio: lo que importa ya está en Oracle. 30 días permite re-poblar `AUD_EVENTO` si se pierde la tabla |
| `*.DLT` | `1209600000` | 14 días | El doble que el original: un DLT se revisa a mano y hay que dar tiempo para diagnosticar y reprocesar |

**Dónde se configura.** En dos niveles; manda el del tópico:

1. **Tópico**: `retention.ms` en `infra/kafka/topics.conf`, aplicado por `kafka-init` al levantar el clúster.
   Se ve en Kafka UI → Topics → `appointments.events` → Settings, y se cambia en caliente con
   `PUT /api/v1/kafka/topics/appointments.events/configs` `{"configs":{"retention.ms":"..."}}` (kafka-admin).
2. **Broker** (valor por defecto para un tópico creado sin `retention.ms`): `KAFKA_LOG_RETENTION_HOURS: 168`
   (= 7 días) en `infra/kafka/compose.yml`.

**Cómo borra Kafka.** No borra mensaje por mensaje, sino **segmentos** completos. Cada partición se guarda en
archivos (segmentos); el segmento activo nunca se borra, y uno cerrado se elimina cuando su mensaje **más nuevo**
supera la retención. Con `segment.ms=86400000` se cierra un segmento por día, así que un evento puede durar
entre 7 y 8 días antes de desaparecer (el broker revisa cada 5 minutos, `log.retention.check.interval.ms`).

**Qué significa en la práctica.**

- **Reprocesar** (`reiniciar-offsets.sh` o `POST /consumer-groups/{groupId}/offsets/reset` con `EARLIEST`) llega
  como máximo a los últimos 7 días de `appointments.events`.
- **Un grupo nuevo** con `auto-offset-reset: earliest` (report y audit) parte desde el evento más antiguo que
  todavía exista, es decir, desde hace 7 días.
- **Si un consumidor está caído más de 7 días**, los eventos que no alcanzó a leer se borran: su offset queda
  fuera de rango y el consumidor salta al más antiguo disponible. Por eso el lag de `report-kpis` y
  `vidasalud-audit` se vigila en Kafka UI.
- **Offsets de los grupos**: Kafka también olvida el offset de un grupo que lleva más de 7 días sin consumidores
  (`offsets.retention.minutes`, por defecto 10080 = 7 días en Kafka 3.9). Al volver, el grupo arranca según
  `auto-offset-reset`.
- **La retención no es respaldo**: los datos permanentes viven en Oracle (proyección de report y `AUD_EVENTO`).
  Kafka es el medio por el que viajan los hechos, no el lugar donde se guardan para siempre.

## Infraestructura (`infra/kafka`)

- ZooKeeper x3 (quórum de 2) y Kafka x3 con Confluent Platform 7.9.8 = Apache Kafka 3.9, la última versión que
  funciona con ZooKeeper (Kafka 4.0 solo soporta KRaft). Los clientes de Spring Boot 4 (Kafka 4.1) son compatibles.
- Dos listeners por broker: `INTERNO` (`kafka-N:29092`, entre brokers, Kafka UI y kafka-init) y `EXTERNO`
  (`${KAFKA_HOST}:9092..9094`, microservicios e IDE).
- `kafka-init` crea y reconcilia los tópicos de `topics.conf`; `kafka-ui` (Kafbat UI, con login) muestra brokers,
  tópicos, mensajes, DLT y consumer groups con su lag.

## Administración

| Tarea | API (`ms-vidasalud-kafka-admin`, rol Admin) | Script (`infra/kafka/scripts`) |
| --- | --- | --- |
| Estado del clúster | `GET /api/v1/kafka/cluster` | `inspeccionar.sh` |
| Crear tópico con particiones, réplicas y configs | `POST /api/v1/kafka/topics` | `crear-topicos.sh` (desde `topics.conf`) |
| Listar / describir (líder, réplicas, ISR, configs) | `GET /api/v1/kafka/topics[/{name}]` | `inspeccionar.sh` |
| Cambiar retención, cleanup.policy, min.insync | `PUT /api/v1/kafka/topics/{name}/configs` | `crear-topicos.sh` (reconcilia) |
| Volver una config al valor del broker | `DELETE /api/v1/kafka/topics/{name}/configs/{key}` | — |
| Aumentar particiones | `PUT /api/v1/kafka/topics/{name}/partitions` | — |
| Eliminar tópico (no los del sistema) | `DELETE /api/v1/kafka/topics/{name}` | — |
| Grupos: estado, miembros, offsets, lag | `GET /api/v1/kafka/consumer-groups[/{groupId}]` | `inspeccionar.sh` |
| Reprocesar o saltar mensajes | `POST /api/v1/kafka/consumer-groups/{groupId}/offsets/reset` | `reiniciar-offsets.sh` |
