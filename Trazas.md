# Trazas distribuidas con Jaeger

## Traza normal de `POST /api/pedidos`

En <http://localhost:16686>: *Service* = `pedidos`, *Span Name* = `http post /api/pedidos`, **Find Traces**.

![Traza normal](img/traza-normal.png)

Traza `5af8ba7…` (15:07:54): **3 spans** de **2 servicios**, duración total **1,6 ms**.

| Span | Servicio | Duración | Qué representa |
|---|---|---|---|
| `http post /api/pedidos` | pedidos | **1,6 ms** | La petición que recibió pedidos (span raíz). |
| `http post` | pedidos | **1,2 ms** | La llamada saliente a inventario hecha con `RestClient`. |
| `http post /api/inventario/{producto}/reservas` | inventario | **198 µs** | La reserva que atendió inventario. Es hija del span anterior porque llegó con el encabezado `traceparent`. |

**Análisis:**

- **Trabajo propio de pedidos:** 1,6 − 1,2 = **≈ 0,4 ms** (validar, guardar el pedido y armar la respuesta).
- **Lo que tarda inventario:** solo **198 µs** (0,2 ms).
- **Red y manejo HTTP entre contenedores:** la llamada vista desde pedidos dura 1,2 ms, pero inventario solo trabajó
  0,2 ms, así que **≈ 1 ms** se va en abrir/usar la conexión, serializar y deserializar el JSON y pasar por la red
  de Docker.

En condiciones normales, **la mayor parte del tiempo no está en ningún servicio sino en la comunicación entre ellos**.
Solo la traza permite ver esto; las métricas de cada servicio por separado no lo muestran.

### Grafo de dependencias

![Grafo de dependencias](img/jaeger-arquitectura.png)

En *System Architecture* Jaeger dibuja `pedidos → inventario` con **13 969** llamadas, calculado solo a partir de las
trazas. El lazo `pedidos → pedidos` (13 984) aparece porque dentro de pedidos el span del servidor tiene como hijo el
span del cliente HTTP; los dos números casi coinciden porque casi todas esas llamadas del cliente terminan en
inventario.

### Dos detalles que encontré

- **Trazas con 2 spans:** al buscar trazas de hace pocos segundos aparecían con solo 2 spans de `pedidos`. Los
  servicios envían sus spans a Jaeger en lotes cada pocos segundos, y el span de inventario todavía no había llegado.
  Al buscar de nuevo unos segundos después, las mismas trazas ya tenían los 3 spans.
- **Trazas "con error" sin fallas activas:** algunas trazas normales salían con un ícono rojo en `pedidos`. Son
  pedidos de `tablet` (404) o `portatil` (409): para un **span de cliente**, OpenTelemetry marca como error cualquier
  respuesta 4xx, porque desde el punto de vista de quien llama la operación no se completó. En el span de servidor
  esos códigos no son error. Por eso la alerta de errores se basa en las métricas de servidor con `status=~"5.."`.

## Traza lenta (`latenciaMs=800`)

```sh
curl -s -X POST "http://localhost:8082/api/fallas?latenciaMs=800"
```

![Traza lenta](img/traza-lenta.png)

Traza `20d04ae…` (15:18:29): duración total **802 ms**.

| Span | Servicio | Duración |
|---|---|---|
| `http post /api/pedidos` | pedidos | **802 ms** |
| `http post` | pedidos | ≈ 801 ms |
| `http post /api/inventario/{producto}/reservas` | inventario | ≈ 800 ms |

**Análisis:** las tres barras ocupan prácticamente **todo el ancho**: casi toda la duración está en el span de
**inventario**. Pedidos no está haciendo nada lento, solo está **esperando** la respuesta de su dependencia; su trabajo
propio sigue siendo de fracciones de milisegundo. Con las métricas solo sabría que el p95 de pedidos y el de
inventario subieron a 0,8 s al mismo tiempo. La traza muestra directamente que el origen está en inventario y que
pedidos solo hereda la demora.

> **Para discutir — si un pedido tarda 2 segundos, ¿cómo sabría sin trazas dónde se fue el tiempo?** Tendría que
> comparar el p95 de cada servicio en Prometheus y adivinar por coincidencia de tiempos, o buscar en los logs de los dos
> servicios líneas cercanas por hora, sin forma segura de saber que pertenecen a la misma petición. Con muchas
> peticiones concurrentes eso es casi imposible. La traza une todo por `traceId` y muestra la duración de cada paso.

## Por qué no aparecen trazas de `/actuator`

`TrazasConfig` descarta los spans de `/actuator/prometheus` y `/actuator/health` antes de enviarlos a Jaeger.
Prometheus y Docker los consultan cada pocos segundos y taparían las trazas útiles. Sus métricas sí se siguen
publicando.
