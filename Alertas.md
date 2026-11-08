# Alertas

Las reglas están en `prometheus/alertas.yml` y se ven en <http://localhost:9090/alerts>. No las modifiqué.

| Regla | Condición | `for` | Severidad |
|---|---|---|---|
| `TasaDeErroresAlta` | Más del 5% de las peticiones de un servicio terminan en 5xx (ventana de 1 min) | 30 s | crítica |
| `LatenciaP95Alta` | El p95 de un servicio supera 500 ms (ventana de 1 min) | 30 s | advertencia |

Ciclo de estados: **Inactive** (la condición no se cumple) → **Pending** (se cumple, pero todavía no durante 30 s) →
**Firing** (lleva 30 s cumpliéndose) → **Inactive** (deja de cumplirse).

## 1. Estado inicial: Inactive

Con tráfico normal, las dos reglas están en **Inactive (2)**.

![Alertas inactive](img/alertas-inactive.png)

## 2. Errores: `TasaDeErroresAlta`

```sh
curl -s -X POST "http://localhost:8082/api/fallas?tasaError=0.3"
# {"latenciaMs":0,"tasaError":0.3}
```

**Pending.** Primero entró solo **inventario**, con un valor de **0,092** (9,2%), activo desde hacía 12,7 s. El valor
es menor al 30% porque la ventana `[1m]` todavía mezclaba datos sin errores con datos con errores.

![TasaDeErroresAlta pending](img/errores-pending.png)

**Firing.** Unos segundos después, las dos instancias estaban en **Firing**: **inventario con 0,324 (32,4%)** y
**pedidos con 0,211 (21,1%)**. Inventario se activó 10 s antes que pedidos: el error nace en inventario y llega a
pedidos cuando este responde `503`. Hay una instancia por servicio porque la regla agrupa por `application`.

![TasaDeErroresAlta firing](img/errores-firing.png)

**Grafana en el mismo intervalo:** las dos líneas del panel *Tasa de errores 5xx* pasan muy por encima de la línea
roja del 5%. En *Pedidos por resultado* aparece la serie `error_inventario` (≈ 150–200 por minuto) y los confirmados
bajan de ≈ 500 a ≈ 370 por minuto. En *Peticiones por endpoint* aparecen las series
`inventario POST .../reservas 500`, `inventario GET /api/inventario/{producto} 500` y `pedidos POST /api/pedidos 503`.

![Fila RED con errores](img/panel-errores-fila.png)

<details><summary>Dashboard completo durante los errores</summary>

![Dashboard durante los errores](img/panel-errores.png)

</details>

## 3. Latencia: `LatenciaP95Alta`

```sh
curl -s -X POST "http://localhost:8082/api/fallas?latenciaMs=800"
# {"latenciaMs":800,"tasaError":0.0}
```

Cada llamada a `/api/fallas` reemplaza la configuración completa, así que la tasa de errores volvió a 0:
`TasaDeErroresAlta` pasó a **Inactive** mientras `LatenciaP95Alta` se encendía.

`LatenciaP95Alta` en **Firing (2)**: **inventario con 0,801 s** y **pedidos con 0,797 s**. Pedidos no tiene ninguna
falla propia: hereda la demora porque espera a inventario en cada `POST`.

![LatenciaP95Alta firing](img/latencia-firing.png)

En Grafana, el panel *Latencia p95* saltó de unos pocos milisegundos a **≈ 800 ms**, por encima de la línea roja de
500 ms. El panel de errores volvió a 0%.

![Fila RED con latencia](img/panel-latencia-fila.png)

<details><summary>Dashboard completo durante la latencia</summary>

![Dashboard durante la latencia](img/panel-latencia.png)

</details>

## 4. Regreso a la normalidad

```sh
curl -s -X DELETE http://localhost:8082/api/fallas
# {"latenciaMs":0,"tasaError":0.0}
```

Después de 1 o 2 minutos las dos alertas volvieron a **Inactive (2)**. No es inmediato porque la ventana `[1m]` de la
consulta todavía incluye los datos malos del último minuto.

![Alertas inactive al final](img/alertas-inactive-final.png)

## Lo que aprendí

- El `for: 30s` evita avisar por un pico de pocos segundos: solo dispara si el problema se sostiene. Se vio en el paso
  de Pending a Firing.
- Las alertas son sobre **síntomas que ve el usuario** (errores y lentitud), no sobre causas como CPU o memoria. Durante
  las fallas, la CPU y la memoria no cambiaron, pero el usuario sí lo habría notado.
- Una alerta dice **qué** servicio tiene el síntoma, pero no **dónde nace**: las dos alertas se encendieron para pedidos
  e inventario, y para saber que la causa estaba en inventario hizo falta la [traza](Trazas) y la
  [correlación con los logs](Correlacion).
- En un entorno real, Prometheus enviaría estas alertas a **Alertmanager** para notificar por correo, Slack o Teams,
  agrupar repetidas y silenciarlas en mantenimientos.
