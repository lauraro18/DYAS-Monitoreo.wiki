# Taller de Monitoreo y Observabilidad

## Integrantes

| Nombre | Correo |
|---|---|
| Laura Sofía Rodriguez Gonzalez | laurarodrgon@unisabana.edu.co |
| Gabriel Armando González Sosa | gabrielgoso@unisabana.edu.co |
| Daniel Felipe Forero Sánchez | danielforsa@unisabana.edu.co |

## Contenido

1. [¿De qué se trata?](#de-qué-se-trata)
2. [Arquitectura de observabilidad](#arquitectura-de-observabilidad)
3. [Métricas](#métricas)
4. [Dashboard](#dashboard)
5. [Trazas](#trazas)
6. [Alertas](#alertas)
7. [Correlación de logs y trazas](#correlación-de-logs-y-trazas)
8. [Reflexión final](#reflexión-final)

---

## ¿De qué se trata?

En este taller levantamos con Docker Compose una tienda de dos servicios (**pedidos** e **inventario**) junto con las herramientas para observarla: **Prometheus** para las métricas, **Grafana** para los dashboards y **Jaeger** para las trazas. La idea es poder saber si el sistema está funcionando bien y, cuando algo falla, encontrar dónde y por qué.

> **Nota:** hicimos el taller en **GitHub Codespaces** (un computador en la nube con Docker), porque Docker Desktop no arrancó en nuestro computador. Por eso las páginas se abren con direcciones `...app.github.dev`.

Primero probamos que los servicios respondieran: consultamos el stock del teclado y creamos un pedido. Después dejamos **k6** generando tráfico durante todo el taller.

![Prueba de los servicios](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Monitoreo/imagenes/01-prueba-servicios.png)

---

## Arquitectura de observabilidad

```mermaid
flowchart LR
    k6["k6<br/>(genera tráfico)"] -->|POST /api/pedidos| pedidos["pedidos<br/>:8081"]
    pedidos -->|"reserva unidades<br/>(con traceparent)"| inventario["inventario<br/>:8082"]
    pedidos -. "envía trazas" .-> jaeger["Jaeger<br/>:16686"]
    inventario -. "envía trazas" .-> jaeger
    prometheus["Prometheus<br/>:9090"] -->|"lee las métricas<br/>cada 5 s"| pedidos
    prometheus -->|"lee las métricas<br/>cada 5 s"| inventario
    grafana["Grafana<br/>:3000"] -->|consultas PromQL| prometheus
    grafana -->|busca trazas| jaeger
```

| Componente | Qué hace |
|---|---|
| **pedidos** | Recibe los pedidos y, antes de confirmarlos, le pide al inventario que reserve las unidades. |
| **inventario** | Guarda el stock. Tiene un simulador de fallas para meter errores o lentitud. |
| **Prometheus** | Cada 5 segundos va a cada servicio y lee sus métricas. También revisa las reglas de alerta. |
| **Grafana** | Muestra las métricas en un dashboard que se carga desde un archivo del repositorio. |
| **Jaeger** | Recibe las trazas y muestra por dónde pasó cada petición y cuánto tardó en cada parte. |
| **k6** | Genera tráfico para que haya datos que mirar. |

Una diferencia importante: las **métricas** las va a buscar Prometheus, mientras que las **trazas** las envía cada servicio a Jaeger.

---

## Métricas

En la página de targets de Prometheus, **pedidos** e **inventario** salen en **UP**, o sea que Prometheus sí puede leer sus métricas.

![Targets](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Monitoreo/imagenes/02-targets.png)

**Peticiones por segundo:**

```text
sum by (application) (rate(http_server_requests_seconds_count{uri!~"/actuator.*"}[1m]))
```

Pedidos recibía unas 18 peticiones por segundo e inventario unas 20.

![Peticiones por segundo](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Monitoreo/imagenes/03-peticiones-por-segundo.png)

**Latencia p95** (el tiempo por debajo del cual queda el 95 % de las peticiones):

```text
histogram_quantile(0.95, sum by (application, le) (rate(http_server_requests_seconds_bucket{uri!~"/actuator.*"}[1m])))
```

Inventario respondía en menos de 1 ms y pedidos en unos 2,75 ms. Pedidos tarda más porque además tiene que llamar al inventario.

![Latencia p95](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Monitoreo/imagenes/04-latencia-p95.png)

**Pedidos por resultado** (métrica de negocio que hicieron en el código):

```text
sum by (resultado) (increase(pedidos_total[5m]))
```

En 5 minutos hubo unos 2 530 pedidos confirmados, 244 sin stock y 224 de producto inexistente. k6 manda a propósito algunos pedidos que deben fallar.

![Pedidos por resultado](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Monitoreo/imagenes/05-pedidos-por-resultado.png)

---

## Dashboard

El dashboard **Tienda - Observabilidad** se carga solo al arrancar Grafana desde el archivo `grafana/dashboards/tienda.json`. Con el tráfico de k6 se ven unas 20 peticiones por segundo, la tasa de errores en 0 % y la latencia p95 en pocos milisegundos.

![Dashboard](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Monitoreo/imagenes/06-dashboard.png)

### Panel agregado por el equipo

Agregamos el panel **"Peticiones por segundo del inventario, por endpoint"** con esta consulta:

```text
sum by (uri) (rate(http_server_requests_seconds_count{application="inventario", uri!~"/actuator.*"}[1m]))
```

Muestra cuántas peticiones recibe cada ruta del inventario: consultar el stock (`/api/inventario/{producto}`) y reservar unidades (`/api/inventario/{producto}/reservas`). Cada una recibía unas 10 por segundo. El panel quedó guardado en `grafana/dashboards/tienda.json`, así que aparece cada vez que se levanta el stack.

![Panel del equipo](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Monitoreo/imagenes/07-panel-equipo.png)

---

## Trazas

Esta es la traza de un pedido normal. Tiene **3 spans** de **2 servicios** y duró 1,2 ms:

1. **pedidos – http post /api/pedidos:** la petición completa.
2. **pedidos – http post:** la llamada de pedidos al inventario.
3. **inventario – http post /api/inventario/...:** lo que hizo el inventario (solo 115 µs).

El span de inventario aparece como hijo del de pedidos porque la petición viajó con el encabezado `traceparent`, que lleva el identificador de la traza de un servicio al otro.

![Traza normal](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Monitoreo/imagenes/08-traza-normal.png)

---

## Alertas

Las reglas están en `prometheus/alertas.yml`:

- **TasaDeErroresAlta:** se dispara si más del 5 % de las peticiones terminan en error 5xx durante 30 segundos.
- **LatenciaP95Alta:** se dispara si la latencia p95 pasa de 500 ms durante 30 segundos.

### Errores

Activamos un 30 % de errores en el inventario:

```bash
curl -s -X POST "localhost:8082/api/fallas?tasaError=0.3"
```

La alerta **TasaDeErroresAlta** pasó a **Firing** para los dos servicios: inventario con 31 % de errores y pedidos con 21 %. Sale para pedidos también porque cada vez que el inventario le falla, pedidos responde con error.

![Alerta de errores en Firing](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Monitoreo/imagenes/09-alerta-errores-firing.png)

En el dashboard, el panel **"Tasa de errores 5xx"** subió de 0 % a casi 30 % y pasó la línea roja del 5 %.

![Panel de errores](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Monitoreo/imagenes/10-panel-errores.png)

### Latencia

Cambiamos los errores por 800 ms de lentitud:

```bash
curl -s -X DELETE localhost:8082/api/fallas
curl -s -X POST "localhost:8082/api/fallas?latenciaMs=800"
```

Primero la alerta **LatenciaP95Alta** pasó a **Pending**: ya se pasaba de 500 ms, pero todavía no llevaba 30 segundos seguidos.

![Alerta de latencia en Pending](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Monitoreo/imagenes/13-alerta-latencia-pending.png)

Luego pasó a **Firing**, con un p95 de unos 0,80 segundos en los dos servicios.

![Alerta de latencia en Firing](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Monitoreo/imagenes/14-alerta-latencia-firing.png)

En la traza lenta se ve que la petición duró 806 ms y que casi todo ese tiempo se fue en el span de **inventario**. Así sabemos que el problema está en el inventario sin revisar el código.

![Traza lenta](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Monitoreo/imagenes/15-traza-lenta.png)

### Vuelta a la normalidad

Quitamos las fallas con `curl -s -X DELETE localhost:8082/api/fallas`. A los dos minutos las dos alertas volvieron a **Inactive**.

![Alertas en Inactive](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Monitoreo/imagenes/16-alertas-inactive.png)

---

## Correlación de logs y trazas

Con los errores activados hicimos el recorrido completo: **la métrica avisa, el log dice qué pasó y la traza muestra el recorrido.**

1. **La métrica avisa:** la alerta TasaDeErroresAlta pasó a Firing.
2. **Los logs:** buscamos la última línea de ERROR de pedidos y, con su traceId, la línea de inventario.

![Logs con el mismo traceId](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Monitoreo/imagenes/11-logs-traceid.png)

- **traceId:** `7c8a4436424eb7b9f6ad54d15824a10f`
- **pedidos** (spanId `4a87abdaa50c713b`): *"El inventario respondió 500"*.
- **inventario** (spanId `20c48eabfcbb8b3d`): *"Falla simulada en el servicio de inventario"*, que es la causa original.

El **traceId es el mismo** en los dos servicios. El **spanId cambia** porque cada servicio registra su propio span.

3. **La traza:** buscamos ese traceId en Jaeger. Los 3 spans salen marcados con el ícono rojo de error, porque el error nació en el inventario y se fue propagando hacia pedidos.

![Traza con error](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Monitoreo/imagenes/12-traza-error.png)

---

## Reflexión final

**¿Qué diferencia hay entre monitoreo y observabilidad? Den un ejemplo con este taller.**

El monitoreo responde preguntas que ya teníamos preparadas, como "¿los errores pasan del 5 %?". Eso es lo que hacen las alertas y el dashboard. La observabilidad nos deja responder preguntas que no teníamos preparadas, usando lo que deja el sistema. En el taller, la alerta nos avisó que había errores en los dos servicios (monitoreo), pero fue con los logs y la traza, siguiendo el mismo traceId, que descubrimos que el error nacía en el inventario y que pedidos solo lo estaba pasando (observabilidad).

**¿Por qué la latencia se mide con percentiles y no con el promedio?**

Porque el promedio esconde a los usuarios a los que les va mal. Si casi todas las peticiones tardan 2 ms y unas pocas tardan varios segundos, el promedio sigue saliendo bajo y parece que todo está bien. El p95 dice cuánto espera el 5 % más lento, que es justo a quienes les está yendo mal.

**¿Por qué los errores 404 y 409 no cuentan para la alerta de tasa de errores?**

Porque no son fallas del sistema: son respuestas correctas a pedidos que no se pueden cumplir. Un 404 dice que el producto no existe y un 409 que no hay stock. El servicio está funcionando bien. Los 5xx sí significan que el servicio falló. Si contáramos los 404 y 409, la alerta sonaría cada vez que alguien pide algo agotado, como los 244 pedidos sin stock que vimos en las métricas.

**¿Qué pasaría con las trazas si `InventarioClienteHttp` usara `RestClient.create()`?**

Las llamadas seguirían funcionando, pero no llevarían el encabezado `traceparent`. Entonces el inventario no sabría que su petición viene de un pedido y empezaría una traza nueva. En Jaeger veríamos dos trazas separadas en vez de una con los 3 spans, y no podríamos seguir un error de un servicio al otro como lo hicimos en la correlación.

**¿Qué tendríamos que agregar a este stack para la bonificación de observabilidad de la entrega 3 en nuestro proyecto?**

Nuestro proyecto, WHEELS, está hecho en Node.js. Entonces, en vez de lo que usa Java, tendríamos que:

- usar `prom-client` para mostrar las métricas en `/metrics` y el SDK de OpenTelemetry para Node para las trazas;
- copiar las carpetas `prometheus/` y `grafana/` y apuntar Prometheus a nuestro backend;
- hacer un dashboard con la latencia p95, la tasa de errores y las peticiones por segundo;
- crear una métrica de negocio, por ejemplo viajes creados o alertas de emergencia enviadas;
- agregar al menos una regla de alerta;
- lograr trazas que pasen por al menos dos componentes;
- escribir los logs con el traceId.
