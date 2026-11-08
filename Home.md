# Taller de Monitoreo y Observabilidad

**Curso:** Diseño y Arquitectura de Software — Universidad de La Sabana
**Repositorio:** <https://github.com/sofypr/DYAS-Monitoreo>
**Equipo:** Zero Day — taller realizado de forma individual

| Integrante | Correo institucional |
|---|---|
| Sofy Alejandra Prada Murillo | sofyprmu@unisabana.edu.co |

## Propósito del taller

Instrumentar una aplicación Java + Spring Boot de dos servicios (`pedidos` e `inventario`) y montar, con un solo
`docker compose up -d --build`, un stack de observabilidad que permita **saber si el sistema funciona bien y, cuando no,
encontrar la causa a partir de datos**:

- **Métricas** (Micrometer → Prometheus → Grafana): cuántas peticiones llegan, cuántas fallan y cuánto tardan.
- **Alertas** (reglas de Prometheus): enterarse de un problema antes que el usuario.
- **Trazas distribuidas** (OpenTelemetry → Jaeger): por qué servicios pasa una petición y dónde se demora.
- **Logs con traceId**: el detalle del error, unido a su traza.

## Verificación del repositorio

`mvn -B verify`: **47 pruebas, 0 fallas, 0 errores**, umbral de cobertura de JaCoCo cumplido y `BUILD SUCCESS`.

![mvn verify](img/mvn-verify.png)

`docker compose up -d --build` y `docker compose ps`: `pedidos`, `inventario`, `prometheus` y `grafana` en
`(healthy)`; `jaeger` en `Up` (no tiene healthcheck).

![docker compose ps](img/compose-ps.png)

## Cambios al repositorio

| Archivo | Cambio |
|---|---|
| `integrantes.txt` | Integrante del taller. |
| `grafana/dashboards/tienda.json` | Nueva fila **"Paneles del equipo Zero Day"** con dos paneles: peticiones por endpoint de inventario (paso 4.4) y SLO de disponibilidad de `POST /api/pedidos` (reto opcional 5). |
| `scripts/evidencias.sh` | Script que recorre los pasos 2, 3, 6 y 7, guarda las salidas en `evidencias/` y se detiene en cada captura. |

## Contenido

1. [Arquitectura de observabilidad](Arquitectura-de-observabilidad)
2. [Métricas](Metricas)
3. [Dashboard](Dashboard)
4. [Trazas](Trazas)
5. [Alertas](Alertas)
6. [Correlación](Correlacion)
7. [Reflexión final](Reflexion-final)
