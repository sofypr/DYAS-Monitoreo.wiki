# Dashboard en Grafana

![Dashboard Tienda - Observabilidad con tráfico normal](img/dashboard.png)

El dashboard **Tienda - Observabilidad** (carpeta *Taller DYAS*) no se creó a mano: Grafana lo **aprovisiona** al
arrancar desde `grafana/dashboards/tienda.json`, y las fuentes de datos desde
`grafana/provisioning/datasources/datasources.yml`. Así queda versionado en Git y cualquiera obtiene lo mismo con
`docker compose up`.

## Paneles

| Fila | Panel | Qué muestra | Lo que se ve en la captura (tráfico normal) |
|---|---|---|---|
| Tráfico HTTP (RED) | **Peticiones por segundo** | Rate por servicio (consulta 3). | Inventario en 20 req/s y pedidos en ≈ 18 req/s desde que arranca k6. |
| | **Tasa de errores 5xx** | Fracción de peticiones en 5xx, con línea roja en el 5% (umbral de `TasaDeErroresAlta`). El `or ... * 0` muestra 0 en lugar de un panel vacío. | 0% para los dos servicios. |
| | **Latencia p95** | p95 por servicio, con línea roja en 500 ms (umbral de `LatenciaP95Alta`). | Pedidos ≈ 3 ms e inventario ≈ 1 ms, después de un pico inicial de la JVM en frío. |
| | **Peticiones por endpoint y código de estado** | Rate por `method`, `uri` y `status`. | Las líneas grandes (≈ 9–10 req/s) son `GET /api/inventario/{producto} 200`, `POST .../reservas 200` y `POST /api/pedidos 201`; abajo, los 404 y 409 de `tablet` y `portatil`. |
| Métricas de negocio | **Pedidos por resultado (por minuto)** | `increase(pedidos_total[1m])` por resultado. | ≈ 500 confirmados por minuto y ≈ 45 de cada tipo de rechazo. |
| | **Stock del inventario** | Gauge `inventario_stock` por producto. | El stock de cada producto baja lentamente con cada pedido confirmado. |
| JVM (USE) | **Memoria heap usada** | Memoria heap de cada JVM. | Forma de sierra entre ≈ 24 y 56 MiB: la memoria sube y el recolector de basura la libera. |
| | **Uso de CPU del proceso** | `process_cpu_usage`. | Por debajo del 1,5%; la carga de k6 es muy liviana para la máquina. |
| **Paneles del equipo Zero Day** | **Inventario: peticiones por segundo por endpoint** *(nuevo)* | `sum by (uri) (rate(http_server_requests_seconds_count{application="inventario", uri!~"/actuator.*"}[1m]))` | Las dos líneas van superpuestas en **10 req/s**: la consulta de stock (`/api/inventario/{producto}`, que llega desde k6) y las reservas (`/api/inventario/{producto}/reservas`, que llegan desde pedidos). |
| | **SLO disponibilidad POST /api/pedidos (30 min)** *(nuevo, reto 5)* | `1 - (5xx de POST /api/pedidos en 30 min) / (total de POST /api/pedidos en 30 min)`. Verde si está en 99% o más, rojo si baja. Los 404/409 cuentan como éxito. | **100,00%** en verde. |

## Paneles nuevos

![Paneles del equipo Zero Day](img/panel-nuevo.png)

Agregué los dos paneles directamente en `grafana/dashboards/tienda.json` (fila "Paneles del equipo Zero Day",
ids 12–14) y subí el cambio al repositorio.

### El panel de SLO durante las fallas

Durante el paso 6 el panel de SLO cambió a **rojo**: con el 30% de errores en inventario, la disponibilidad de
`POST /api/pedidos` en la ventana de 30 minutos bajó a **95,61%**, por debajo del objetivo del 99%.

![SLO en rojo durante los errores](img/panel-slo-errores.png)

Unos minutos después, ya con los errores apagados y la latencia activada, el panel seguía en rojo (**93,64%**, ver
[Alertas](Alertas)). Esto muestra la diferencia entre una alerta y un SLO: la alerta mira el último minuto y se apaga
en cuanto el problema desaparece, mientras que el SLO "recuerda" los errores durante toda su ventana. Eso permite saber
cuánto margen de error (*error budget*) queda.

### Comprobación de que los paneles quedaron versionados

Recreé el stack desde cero, borrando también los volúmenes:

```sh
docker compose down -v
docker compose up -d --build
```

Los paneles siguen apareciendo, porque Grafana los vuelve a leer del archivo en cada arranque. Para la captura lancé
2 minutos de tráfico con k6: el panel de inventario vuelve a mostrar las dos líneas en 10 req/s y el SLO aparece en
**100,00%**. El SLO volvió a verde porque `down -v` también borró el volumen de Prometheus, así que ya no existían los
errores de la prueba anterior.

![Paneles después de recrear el stack](img/panel-nuevo-recreado.png)

> **Nota sobre las capturas:** cerca de las 3:05 p. m. se ve una caída corta del tráfico en todas las gráficas. Es el
> momento en que terminó la primera ejecución de k6 (12 minutos) y lancé una segunda para tener tráfico durante las
> pruebas de fallas.
