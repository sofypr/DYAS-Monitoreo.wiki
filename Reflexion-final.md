# Reflexión final

## 1. ¿Qué diferencia hay entre monitoreo y observabilidad? Ejemplo con este taller

El **monitoreo** responde preguntas que se definen de antemano y avisa cuando algo se sale de lo normal: en el taller,
las reglas `TasaDeErroresAlta` y `LatenciaP95Alta` vigilan dos condiciones fijas (más de 5% de 5xx, p95 mayor a
500 ms). La **observabilidad** es poder entender el sistema a partir de sus datos ante preguntas que no se anticiparon.

Cuando activé `latenciaMs=800`, el monitoreo me dijo que **pedidos e inventario** estaban lentos (las dos instancias
de `LatenciaP95Alta` en Firing, con 0,80 s). Pero la pregunta "¿por qué pedidos, si no le cambié nada?" la respondí
abriendo una traza en Jaeger: de los 802 ms, prácticamente todo estaba en el span de inventario. Lo mismo con los
errores: la alerta se encendió para los dos servicios, y fueron los logs con el traceId `9883fcff…` y la traza con
`FallaSimuladaException` los que mostraron que el error nacía en inventario. Ninguna alerta estaba pensada para eso:
se pudo averiguar porque el sistema emite métricas con etiquetas, trazas y logs correlacionados.

## 2. ¿Por qué la latencia se mide con percentiles y no con el promedio?

Porque el promedio esconde a los usuarios que peor la pasan. Si 95 peticiones tardan 10 ms y 5 tardan 2 s, el
promedio es 110 ms: un número que no describe a nadie y que parece aceptable, aunque 1 de cada 20 usuarios espera 2
segundos. El p95 dice "el 95% tardó menos que esto", así que refleja la experiencia de la cola lenta, que es la que
genera quejas. Además, en sistemas con varias llamadas por petición, la probabilidad de que una petición toque al menos
un caso lento crece con el número de llamadas, por lo que la cola importa todavía más. Por eso los SLO y nuestras
alertas se definen sobre p95/p99. En el taller esto solo es posible porque activamos `percentiles-histogram`: sin
*buckets* Prometheus no puede calcular percentiles.

## 3. ¿Por qué los errores 404 y 409 no cuentan para la alerta de tasa de errores?

Porque no son fallas del servicio. Un `404` (el producto `tablet` no existe) y un `409` (no hay stock de `portatil`)
son respuestas **correctas** a solicitudes que no se pueden cumplir; el servicio hizo exactamente lo que debía. Una
alerta debe tener una acción clara para el equipo: si contáramos los 4xx, la alerta se dispararía con el tráfico normal
de k6 (alrededor del 10% de las respuestas son 404 o 409) y nadie podría arreglar nada, lo que entrena al equipo a ignorar las alertas. Los 5xx sí
significan que el sistema falló (un bug, una dependencia caída, un timeout). Los 4xx siguen siendo información valiosa,
pero como métrica de negocio (`pedidos_total{resultado="sin_stock"}`) o, si se disparan de forma anormal, como señal de
un cliente mal integrado.

## 4. ¿Qué pasaría con las trazas si `InventarioClienteHttp` usara `RestClient.create()`?

La llamada a inventario seguiría funcionando igual, pero el cliente creado con `RestClient.create()` no tiene la
instrumentación de observación que Spring Boot agrega al `RestClient.Builder` inyectado. Por lo tanto:

- no se crearía el span de cliente `http post` en pedidos, y
- la petición a inventario **no llevaría el encabezado `traceparent`**.

Inventario, al no recibir contexto, iniciaría una traza **nueva** con otro `traceId`. En Jaeger se verían dos trazas
separadas (una de pedidos y otra de inventario) en lugar de una con 3 spans; el grafo `pedidos → inventario` de *System
Architecture* desaparecería, y en el paso 7 el `traceId` del log de pedidos **no** aparecería en los logs de
inventario, así que la correlación se rompería justo cuando más la necesitamos.

## 5. ¿Qué tendríamos que agregar a nuestro proyecto para la bonificación de observabilidad de la entrega 3?

**Proyecto:** [CampusFix](https://github.com/Jcstevez/CampusFix), el sistema de reporte y seguimiento de incidencias
del campus (tecnología e infraestructura). Es **un solo servicio** Java 21 con arquitectura hexagonal, servidor
`com.sun.net.httpserver` (sin Spring Boot), base H2 en memoria y un `docker-compose.yml` con un único contenedor `app`.

La diferencia importante con el taller: **CampusFix no usa Spring Boot**, así que no tenemos Actuator ni la
autoconfiguración que en el taller nos daba métricas y trazas "gratis". Tenemos que conectar las piezas a mano.
Además, la regla de dependencias de `ArquitecturaTest` obliga a que todo lo de observabilidad viva en
**adaptadores y `bootstrap`**, nunca en `domain` ni en `application`.

### a) Trazas y logs: agente de OpenTelemetry (sin tocar código)

El agente Java de OpenTelemetry instrumenta el servidor HTTP del JDK (spans y métricas de servidor) y también JDBC.
En el `Dockerfile` agregamos el jar del agente y en el `docker-compose.yml`:

```yaml
environment:
  JAVA_TOOL_OPTIONS: "-javaagent:/app/opentelemetry-javaagent.jar"
  OTEL_SERVICE_NAME: campusfix
  OTEL_EXPORTER_OTLP_ENDPOINT: http://jaeger:4318
  OTEL_METRICS_EXPORTER: none   # las métricas van por Prometheus (como en el taller)
  OTEL_LOGS_EXPORTER: none
```

Cada `POST /incidencias` aparecería en Jaeger con el span HTTP y, dentro, los spans de las consultas a H2 de
`IncidenciaRepositorioJdbc`: así vemos cuánto del tiempo es clasificación, cuánto base de datos y cuánto los avisos
síncronos de los observers (una limitación que ya documentamos en `docs/arquitectura.md`).

**Trazas que crucen dos componentes:** hoy H2 corre dentro del mismo proceso y `ExternalMaintenanceClient` es una
simulación en memoria. Para tener una traza distribuida de verdad, la opción natural es convertir el sistema de
mantenimiento en un **servicio aparte** y llamarlo con `java.net.http.HttpClient`, que el agente también instrumenta y
al que le agrega el `traceparent`. La otra alternativa es pasar de H2 a un contenedor PostgreSQL.

**Logs con traceId:** hoy solo hay un `System.Logger` para el error 500. Lo cambiaríamos por SLF4J + Logback con
`%X{trace_id}` en el patrón, que el agente llena automáticamente, para repetir la correlación log → traza del paso 7.

### b) Métricas RED por endpoint: Micrometer en el adaptador HTTP

Las métricas HTTP del agente salen por método y código, pero **no por endpoint**: `ServidorHttp` registra un único
contexto `/` y enruta a mano. Nuestro SLO del Corte 2 es por endpoint, así que agregamos `micrometer-registry-prometheus`
y medimos en `ServidorHttp.manejar(...)` con un `Timer` etiquetado:

```java
Timer.builder("http.server.requests")
     .tag("method", ex.getRequestMethod())
     .tag("uri", plantilla(ruta))      // "/incidencias/{id}", nunca "/incidencias/INC-42"
     .tag("status", String.valueOf(estado))
     .publishPercentileHistogram()      // necesario para histogram_quantile (p95)
     .register(registro)
     .record(duracion);
```

La etiqueta `uri` usa la **plantilla** de la ruta, como hace Spring en el taller: con el id real cada incidencia
crearía una serie nueva en Prometheus. Las métricas se exponen en un `GET /metrics` servido en un puerto interno que
no se publica en el `docker-compose`. Los *binders* `JvmMemoryMetrics` y `ProcessorMetrics` se registran a mano en
`bootstrap/Aplicacion`.

### c) Métricas de negocio ligadas a los retos

Aprovechamos el **Observer** que ya existe: un `MetricasIncidenciaObserver` en `adapter/out/metricas`, registrado en
`Aplicacion` como los otros tres observers.

| Métrica | Tipo | Reto |
|---|---|---|
| `incidencias_reportadas_total{tipo, prioridad}` | Counter | **Reto 2:** permite ver si la clasificación automática se carga hacia un tipo (por ejemplo, si casi todo cae en infraestructura por la regla de empate). |
| `incidencias_escaladas_total{prioridad}` | Counter | **Reto 1b:** cuántos reportes vencieron su SLA en `POST /seguimiento/revisar`. Es la medida directa de "reportes que quedan en el olvido". |
| `notificaciones_fallidas_total{observer}` | Counter | **Reto 1a:** cuántas veces falló un aviso (correo a TI, alerta, mantenimiento). Se mide con un decorador alrededor de cada observer, para no meter Micrometer en `IncidenciaSubject`. |
| `seguimiento_ultima_revision_segundos` | Gauge | **Reto 1b:** cuándo se corrió la última revisión. Como hoy se dispara a mano, esta métrica nos avisa si nadie la está ejecutando. |

El reto 3 (QR) se ve en las métricas HTTP comparando `uri="/incidencias/qr"` con `uri="/incidencias"`.

### d) Dashboard y alertas con los números de nuestro `perf/SLO.md`

- Prometheus, Grafana y Jaeger en el `docker-compose.yml`, junto a `app`, copiando las carpetas `prometheus/` y
  `grafana/` del taller y cambiando el *target* por `app:<puerto de métricas>`.
- **Dashboard:** p95 por `uri` con líneas de referencia en **500 ms** (`POST /incidencias`, `POST /incidencias/qr`,
  `GET /incidencias/{id}`) y **1000 ms** (`POST /seguimiento/revisar`); tasa de errores con línea en **1%**; una fila de
  negocio con las métricas de la tabla anterior; y un panel de disponibilidad como el que agregué en este taller.
- **Alertas** (`alertas.yml`):

  | Regla | Condición | `for` |
  |---|---|---|
  | `LatenciaP95FueraDeSlo` | p95 de un endpoint de reporte > 0,5 s (o de `revisar` > 1 s) | 1m |
  | `ErroresFueraDeSlo` | 5xx > 1% de las peticiones (los 400/404/409 de `ServidorHttp` no cuentan) | 1m |
  | `IncidenciaAltaEscalada` | `increase(incidencias_escaladas_total{prioridad="ALTA"}[15m]) > 0` | — |
  | `SeguimientoSinEjecutar` | `time() - seguimiento_ultima_revision_segundos > 900` | 5m |

  Las dos últimas son alertas **de negocio**: avisan cuando el sistema funciona técnicamente pero no está cumpliendo
  su propósito, que nada quede en el olvido.

### e) Seguridad

El endpoint de métricas solo debe ser accesible desde la red interna de Docker; Grafana sin `admin/admin`; y las
trazas no deben llevar datos personales del reportante cuando agreguemos la autenticación pendiente para el Corte 3.

## Aprendizajes

- Las tres señales se complementan: la **métrica** avisa, el **log** explica y la **traza** ubica.
- Tener la configuración como código (dashboard, fuentes de datos, alertas) hace que el stack sea reproducible: lo
  comprobé al recrear el stack con `down -v` y ver que mis paneles seguían ahí.
- La observabilidad se diseña desde el inicio: detalles como el histograma, el muestreo o usar el `RestClient.Builder`
  correcto son los que deciden si, el día del incidente, los datos sirven o no.
