# Métricas con Prometheus

> Todas las capturas se tomaron el 8 de noviembre de 2026 con k6 generando tráfico (10 iteraciones/s).
> Las horas de Prometheus están en UTC (19:55 UTC = 2:55 p. m. en Colombia).

## Targets

![Targets en UP](img/targets-up.png)

Los dos servicios del job `tienda`, `pedidos:8081` e `inventario:8082`, aparecen en **UP** (2/2 up), con lecturas
cada pocos segundos que tardan entre 6 y 8 ms. Prometheus logra hacer `GET /actuator/prometheus` a cada uno. Si alguno
estuviera **DOWN**, `up{job="tienda"}` valdría 0 para ese servicio y las demás gráficas quedarían sin sus datos.

## Consulta 3 — Rate (peticiones por segundo)

```promql
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

![Consulta 3](img/consulta3.png)

| application | Resultado |
|---|---|
| inventario | **20 req/s** (estable) |
| pedidos | **≈ 18,2 – 18,5 req/s** |

**Interpretación:** es la **R** del método RED. `rate(...[1m])` convierte el contador (que solo crece) en peticiones
por segundo del último minuto, y `sum by (application)` deja una línea por servicio. Se excluye `/actuator` para no
contar las lecturas de Prometheus ni los *healthchecks*. La gráfica sube desde 0 cuando arranca k6 y se estabiliza en
menos de un minuto.

Los números cuadran con el script de k6. Por cada iteración (10 por segundo):

- **inventario** recibe la consulta directa de stock **y** la reserva que le pide pedidos: 10 + 10 = **20 req/s**;
- **pedidos** recibe el `POST` (10 req/s) y, solo cuando el pedido se crea (`201`, 11 de cada 13 productos), el `GET`
  de consulta (≈ 8,5 req/s): **≈ 18,5 req/s**.

## Consulta 5 — Errors (fracción de 5xx)

```promql
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*", status=~"5.."}[1m]))
  /
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

**Sin fallas activas** la consulta devuelve *Empty query result*: no existe ninguna serie con `status=~"5.."`, así que
no hay nada que dividir. Eso significa 0% de errores, no que la consulta esté mal.

**Con `tasaError=0.3` (paso 6):**

![Consulta 5](img/consulta5.png)

| application | Resultado |
|---|---|
| inventario | **≈ 0,30 – 0,33** (30–33%) |
| pedidos | **≈ 0,19 – 0,21** (19–21%) |

**Interpretación:** es la **E** de RED: qué fracción de las peticiones terminó en error del servidor. Inventario queda
cerca del 30% configurado en el simulador (la variación se debe a que la falla es aleatoria). Pedidos también sube
porque, cuando la reserva en inventario falla, pedidos responde `503`. Su porcentaje es menor que el de inventario
porque los `GET /api/pedidos/{id}` no dependen de inventario y siguen respondiendo `200`: de ≈ 16 req/s de pedidos,
solo fallan los ≈ 3 `POST` por segundo que reciben un 500 de inventario. Solo se cuentan los `5xx` porque son fallas
**del servicio**; los `404`/`409` son respuestas correctas a solicitudes que no se pueden cumplir.

## Consulta 6 — Duration (latencia p95)

```promql
histogram_quantile(0.95, sum by (application, le) (rate(http_server_requests_seconds_bucket{uri!~"/actuator.*"}[1m])))
```

![Consulta 6](img/consulta6.png)

| application | Normal | Con `latenciaMs=800` (paso 6) |
|---|---|---|
| inventario | **≈ 1 ms** | **0,80 s** |
| pedidos | **≈ 3 ms** | **0,80 s** |

**Interpretación:** es la **D** de RED. El 95% de las peticiones del último minuto tardó menos que este valor.
`histogram_quantile` lo estima a partir de los *buckets* (`le`) que publica Micrometer gracias a
`percentiles-histogram.http.server.requests=true`; sin esa propiedad no habría `_bucket` y la consulta estaría vacía.

En la captura el p95 empieza alto (≈ 10 ms en pedidos) y baja hasta estabilizarse: son las primeras peticiones, cuando
la JVM todavía está "en frío" (cargando clases y compilando código). En régimen normal pedidos tarda ≈ 3 ms porque cada
`POST` incluye la llamada a inventario, que por sí sola tarda ≈ 1 ms.

Con 800 ms de latencia en inventario, el p95 de **pedidos** también sube a 0,80 s (ver [Alertas](Alertas)), porque
cada `POST /api/pedidos` espera la reserva en inventario: la latencia de una dependencia se suma a la del servicio que
la llama.

## Consulta 7 — Métrica de negocio (pedidos por resultado)

```promql
sum by (resultado) (increase(pedidos_total[5m]))
```

![Consulta 7](img/consulta7.png)

| resultado | Resultado (últimos 5 min) |
|---|---|
| confirmado | **≈ 2500** |
| producto_inexistente | **≈ 260** |
| sin_stock | **≈ 220** |

**Interpretación:** es una métrica propia (Counter `pedidos` en `PedidoService`, publicado como `pedidos_total`).
`increase(...[5m])` da cuántos pedidos hubo en los últimos 5 minutos por resultado; por eso la línea crece durante los
primeros 5 minutos de tráfico y luego se estabiliza. A diferencia de las métricas HTTP, habla **el idioma del negocio**:
no dice "hubo 409", dice "se rechazaron pedidos por falta de stock". La proporción coincide con el script de k6:
11 de cada 13 productos existen y tienen stock, `tablet` no existe y `portatil` no tiene stock.

## Otras consultas del paso 3

| # | Consulta | Lo que muestra |
|---|---|---|
| 1 | `up{job="tienda"}` | `1` para los dos servicios. |
| 2 | `http_server_requests_seconds_count{application="pedidos"}` | Contadores crudos, una serie por `method`/`uri`/`status`. Solo crecen; por eso se grafican con `rate`. |
| 4 | `sum by (application, status) (rate(...))` | Aparecen `200`, `201`, `404` y `409` (y `500`/`503` durante el paso 6). |
| 8 | `inventario_stock` | Una serie por producto; las de `teclado`, `mouse`, etc. bajan con cada pedido confirmado y `portatil` está en 0. |
| 9 | `sum by (application) (jvm_memory_used_bytes{area="heap"})` | Memoria heap de cada JVM, en forma de sierra por el recolector de basura. |

> **Para discutir — ¿los 404 y 409 deberían contar como errores?** No para esta alerta. Un `404` (producto
> inexistente) o un `409` (sin stock) significa que el servicio funcionó y respondió correctamente a una solicitud que
> no se podía cumplir. Si se contaran, la alerta se dispararía con el comportamiento normal de los usuarios (con el
> tráfico de k6, alrededor del 10% de las respuestas son 404 o 409) y no habría ninguna acción que tomar. Los `5xx`
> sí indican que el servicio falló. Los 4xx sirven como **métrica de negocio** (por eso existe `pedidos_total` con
> `resultado="sin_stock"`).
