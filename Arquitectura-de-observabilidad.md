# Arquitectura de observabilidad

## Diagrama

```mermaid
flowchart LR
    k6["k6<br/>(generador de tráfico)"]

    subgraph app["Aplicación — imagen dyasmonitoreo/tienda:1.0"]
        ped["pedidos :8081<br/>perfil 'pedidos'"]
        inv["inventario :8082<br/>perfil 'inventario'<br/>+ simulador de fallas"]
    end

    subgraph obs["Stack de observabilidad"]
        prom["Prometheus :9090<br/>scrape cada 5 s<br/>+ reglas de alerta"]
        graf["Grafana :3000<br/>dashboard aprovisionado"]
        jae["Jaeger :16686<br/>recibe OTLP :4318"]
    end

    k6 -- "POST /api/pedidos<br/>GET /api/pedidos/{id}" --> ped
    k6 -- "GET /api/inventario/{producto}" --> inv
    ped -- "POST /reservas<br/>+ encabezado traceparent" --> inv

    ped -. "spans (push, OTLP/HTTP)" .-> jae
    inv -. "spans (push, OTLP/HTTP)" .-> jae

    prom -- "GET /actuator/prometheus (pull)" --> ped
    prom -- "GET /actuator/prometheus (pull)" --> inv

    graf -- "PromQL" --> prom
    graf -- "traza por traceId" --> jae
```

Las flechas indican quién inicia la comunicación. Las líneas punteadas son **push** (los servicios envían sus spans a
Jaeger); las sólidas que salen de Prometheus son **pull** (Prometheus va a buscar las métricas).

## Qué hace cada componente (en mis palabras)

| Componente | Qué hace |
|---|---|
| **pedidos** | Recibe los pedidos. Antes de confirmarlos le pide a inventario que reserve las unidades. Cuenta cada pedido según su resultado en la métrica propia `pedidos_total` (Counter). Si inventario falla, responde `503`. |
| **inventario** | Guarda el stock en memoria y lo publica como `inventario_stock` (Gauge). Tiene un simulador de fallas (`/api/fallas`) con el que se agregan errores o latencia en caliente para ver cómo reacciona el stack. |
| **Spring Boot Actuator + Micrometer** | Dentro de cada servicio. Micrometer mide automáticamente las peticiones HTTP (`http_server_requests_seconds`) y la JVM, y Actuator las expone en `/actuator/prometheus` en formato de texto. Con `percentiles-histogram` se publican los *buckets* que permiten calcular el p95. |
| **OpenTelemetry (Micrometer Tracing)** | Dentro de cada servicio. Crea un span por cada petición recibida y por cada llamada saliente, y los envía a Jaeger por OTLP. El `RestClient.Builder` autoconfigurado agrega el encabezado `traceparent` para que inventario continúe la misma traza. |
| **Prometheus** | Base de datos de series de tiempo. Cada 5 s lee las métricas de los dos servicios (job `tienda`), las guarda y evalúa las reglas `TasaDeErroresAlta` y `LatenciaP95Alta`. |
| **Grafana** | Visualiza. Consulta a Prometheus con PromQL para pintar el dashboard *Tienda - Observabilidad*. Las fuentes de datos y el dashboard se cargan desde archivos del repositorio (aprovisionamiento), así que cualquiera obtiene el mismo resultado. |
| **Jaeger** | Recibe los spans, los arma en trazas por `traceId` y permite buscarlas y ver en qué servicio se fue el tiempo. También dibuja el grafo de dependencias `pedidos → inventario`. |
| **k6** | Genera tráfico constante (10 iteraciones/s ≈ 28 peticiones HTTP/s) mezclando pedidos válidos, sin stock (`409`) y de productos inexistentes (`404`). |

## Configuración clave

- `application.properties`: expone `health,info,prometheus`; agrega la etiqueta `application`; activa el histograma de
  `http.server.requests`; desactiva el push de métricas por OTLP; muestrea el 100% de las trazas.
- `TrazasConfig`: no envía a Jaeger los spans de `/actuator` (Prometheus y Docker los consultan cada pocos segundos y
  llenarían Jaeger de ruido).
- `ManejadorErrores`: traduce excepciones a códigos HTTP. Para los 5xx escribe un log `ERROR` (con traceId) y marca el
  error en la observación HTTP y en el span, para que la métrica tenga la etiqueta `exception` y la traza salga en rojo.
