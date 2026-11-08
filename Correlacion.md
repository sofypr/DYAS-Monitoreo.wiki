# Correlación métrica → log → traza

Recorrido completo de diagnóstico con `tasaError=0.3` activo (8 de noviembre de 2026, 3:13 p. m.).

## 1. La métrica avisa

La alerta `TasaDeErroresAlta` está en **Firing** para `pedidos` (21%) e `inventario` (32%) (ver [Alertas](Alertas)).
Sé **que** algo falla, pero no **qué** ni **en qué petición**.

## 2. El log de pedidos dice qué pasó y en qué petición

```sh
docker compose logs pedidos | grep ERROR
```

```text
pedidos-1  | 2026-11-08T20:13:44.560Z ERROR 1 --- [pedidos] [io-8081-exec-10] [9883fcffc4f29ea27d539ccbfb8ad0e0-935c904912686314] e.u.dyas.tienda.comun.ManejadorErrores   : Error al atender la solicitud: El inventario respondió 500
```

El bloque entre corchetes `[traceId-spanId]` lo agrega Spring Boot automáticamente mientras hay una traza activa:

- **traceId:** `9883fcffc4f29ea27d539ccbfb8ad0e0` identifica la petición completa en todos los servicios.
- **spanId:** `935c904912686314` identifica el span de pedidos que escribió el log.

El mensaje (*El inventario respondió 500*) indica que el problema no está en pedidos sino en su dependencia.

## 3. El mismo traceId en los logs de inventario

```sh
docker compose logs inventario | grep 9883fcffc4f29ea27d539ccbfb8ad0e0
```

```text
inventario-1  | 2026-11-08T20:13:44.559Z ERROR 1 --- [inventario] [nio-8082-exec-9] [9883fcffc4f29ea27d539ccbfb8ad0e0-7a704de72453ed44] e.u.dyas.tienda.comun.ManejadorErrores   : Error al atender la solicitud: Falla simulada en el servicio de inventario
```

| | pedidos | inventario |
|---|---|---|
| traceId | `9883fcffc4f29ea27d539ccbfb8ad0e0` | `9883fcffc4f29ea27d539ccbfb8ad0e0` (**el mismo**) |
| spanId | `935c904912686314` | `7a704de72453ed44` (**distinto**: cada servicio registra su propio span) |
| Hora | 20:13:44.**560** | 20:13:44.**559** |
| Mensaje | El inventario respondió 500 | **Falla simulada en el servicio de inventario** |

Aquí aparece la causa original. Además, inventario registró el error **1 ms antes** que pedidos: el error nace en
inventario y después pedidos lo reporta.

## 4. La traza muestra el recorrido

<http://localhost:16686/trace/9883fcffc4f29ea27d539ccbfb8ad0e0>

![Traza con error](img/traza-error.png)

La traza `9883fcf…` dura **2,3 ms** y tiene 3 spans de 2 servicios, **los tres con el ícono rojo de error**. Al abrir
el span de inventario (`http post /api/inventario/{producto}/reservas`, 500 µs, producto `monitor`) se ve:

- `error = true` y `exception = FallaSimuladaException`;
- un evento `exception` con el mensaje *Falla simulada en el servicio de inventario* y el *stacktrace*;
- `SpanID: 7a704de72453ed44`, **el mismo spanId del log de inventario**.

## Conclusión

| Señal | Qué aportó |
|---|---|
| **Métrica / alerta** | El aviso: más del 5% de errores 5xx en los dos servicios. |
| **Log** | El detalle del error y el **traceId** de una petición concreta que falló. |
| **Traza** | El recorrido de esa petición: el error se originó en inventario (`FallaSimuladaException`) y pedidos lo propagó como error. |

El **traceId** es lo que une las tres señales, y el **spanId** permite ir del log exacto al span exacto. Esto funciona
porque `ManejadorErrores` escribe el log de error y marca el error en el span y en la observación HTTP; sin esas líneas
la traza no saldría en rojo y la etiqueta `exception` de la métrica diría `none`.

> Aquí uso `docker compose logs` porque son pocos contenedores en una sola máquina. Con varios servidores haría falta
> centralizar los logs (Grafana Loki, Elasticsearch/OpenSearch) para buscarlos por traceId desde un solo lugar.
