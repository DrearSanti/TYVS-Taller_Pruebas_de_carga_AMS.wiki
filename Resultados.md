Todas las corridas de esta página se ejecutaron el 19 de septiembre de 2026 con el script `register_voter_k6.js` contra el servicio alojado en la máquina virtual, salvo donde se indique lo contrario.

## Matriz de pruebas de rendimiento

| Escenario | Modelo | Duración | SLO | Peticiones | p95 | Negocio incorrecto | Resultado | Artefacto |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline | Cerrado, 20 VUs constantes | 5 min | p95 ≤ 300 ms | 58 357 | 4 ms | 0 | Cumple | `perf/results/baseline.json` |
| Carga | Cerrado, rampa 0→200 VUs | 14 min | p95 ≤ 300 ms | 1 338 920 | 17 ms | 0 | Cumple | `perf/results/load.json` |
| Estrés | Cerrado, rampa 200→600 VUs | 10 min | error < 1 % | 2 190 256 | 43 ms | 0,0000457 % | Cumple | `perf/results/stress.json` |

Los cuatro thresholds definidos en el script quedaron en verde en los tres escenarios.

## Comparación contra el baseline

| Escenario | VUs | Peticiones | Throughput medio | p95 | Variación del p95 | Variación del throughput |
| --- | --- | --- | --- | --- | --- | --- |
| Baseline | 20 | 58 357 | 195 req/s | 4 ms | referencia | referencia |
| Carga | hasta 200 | 1 338 920 | 1 594 req/s | 17 ms | +325 % | +718 % |
| Estrés | hasta 600 | 2 190 256 | 3 650 req/s | 43 ms | +975 % | +1 772 % |

El throughput medio se calculó dividiendo el total de peticiones entre la duración completa del escenario, por lo que incluye los tramos de rampa y no solo el nivel sostenido. Es una cifra conservadora: el throughput en el tramo estable fue mayor.

La lectura de estos porcentajes es la que da sentido al ejercicio. Multiplicando la carga por treinta, el throughput creció casi dieciocho veces mientras la latencia p95 creció once veces. El sistema reparte su capacidad entre más clientes sin colapsar, que es el comportamiento de un sistema en régimen lineal. Un sistema saturado mostraría lo contrario: throughput estancado y latencia disparándose de forma no proporcional.

En ninguna corrida se llegó cerca del SLO de 300 ms. Con 600 usuarios virtuales, el p95 se quedó en el 14 % del presupuesto de latencia disponible.

CAPTURA: salida de k6 al finalizar el escenario baseline
<img width="1917" height="580" alt="image" src="https://github.com/user-attachments/assets/fae1604d-101d-4242-b62d-19988d1fbd7b" />

[CAPTURA: salida de k6 al finalizar el escenario load]

[CAPTURA: salida de k6 al finalizar el escenario stress]

## El único error de toda la campaña

El escenario de estrés registró un fallo:

```
WARN[0002] Request Failed  error="Post \"http://192.168.242.129:8080/register\": request timeout"
```

Una petición de 2 190 256, equivalente a una tasa de 0,0000457 %. Comparado con el umbral del 1 %, es cuatro órdenes de magnitud menor, y el gate pasa sin objeción.

Lo interesante no es la tasa sino el instante. El marcador `[0002]` indica que ocurrió a los dos segundos de iniciada la corrida, cuando la rampa apenas comenzaba a subir desde doscientos usuarios virtuales. No ocurrió en el pico de seiscientos, que es donde uno esperaría encontrar problemas.

La explicación más probable es el arranque en frío de la máquina virtual de Java: en los primeros segundos el código todavía se interpreta, el compilador JIT no ha optimizado las rutas calientes, y cualquier estructura interna que se llene bajo demanda está vacía. Una carga de doscientos usuarios llegando a un proceso en ese estado encuentra un sistema que aún no está en régimen.

Este hallazgo es justamente el tipo de cosa que el material del curso señala bajo el error de ignorar fallos intermitentes. Si solo se mirara la tasa, no habría nada que reportar. El tipo de error, en cambio, sí dice algo: un timeout no es un rechazo, es el sistema que no alcanzó a responder.

La acción derivada está registrada en [Mejoras propuestas](Mejoras-propuestas).

## Efecto del aislamiento del inyector

El escenario baseline se ejecutó dos veces con configuraciones de ambiente distintas, lo que permite cuantificar el costo de haber separado el inyector del servidor.

| Ambiente | Peticiones | Throughput | p95 |
| --- | --- | --- | --- |
| Todo en el anfitrión, por loopback | 58 920 | 196 req/s | 2 ms |
| Servicio en máquina virtual, k6 en el anfitrión | 58 357 | 195 req/s | 4 ms |

El throughput es prácticamente idéntico, con una diferencia inferior al 1 %. La latencia p95, en cambio, se duplicó.

Esa combinación es informativa. Si la red virtual fuera un cuello de botella, el throughput habría caído; no cayó. Los dos milisegundos adicionales son el peaje que paga cada petición al atravesar VMnet1 en lugar de quedarse dentro de la misma máquina, un costo fijo por petición que no limita la capacidad del sistema.

Dicho de otro modo: el servicio hace el mismo trabajo a la misma velocidad, y lo que cambió es la distancia que recorre cada petición.

## Contraste con el endpoint sin defecto de conexiones

Al comienzo de la campaña se ejecutó una corrida con `register_person_k6.js`, que ejercita un camino de código distinto. Se conserva en `perf/results/summary-baseline.json` como material de contraste, y no forma parte de la matriz oficial.

| Script | Ambiente | VUs | Peticiones | Throughput | p95 |
| --- | --- | --- | --- | --- | --- |
| register_person_k6.js | Anfitrión, loopback | 20 | 6 484 046 | 21 613 req/s | 1,64 ms |
| register_voter_k6.js | Anfitrión, loopback | 20 | 58 920 | 196 req/s | 2 ms |

Con el mismo hardware, el mismo número de usuarios virtuales y el mismo ambiente, un camino de código atiende ciento diez veces más peticiones que el otro.

La diferencia es el acceso a la base de datos. El método `registerVoter` realiza dos operaciones por petición, y el repositorio abre una conexión nueva en cada una mediante `DriverManager.getConnection`, sin pool. Son dos conexiones creadas y destruidas por cada petición atendida.

Esta comparación es la evidencia más limpia del defecto en toda la campaña, y sirve de insumo al bloque de observabilidad.

## Observación sobre la resolución de las mediciones

La corrida de personas reporta un mínimo de 0 ms en la duración de las peticiones y en la duración de las iteraciones. Eso indica que la medición topó contra la resolución del reloj del sistema en Windows, que ronda el milisegundo.

En consecuencia, los valores de p95 de 2 ms y 4 ms deben leerse como órdenes de magnitud y no como cifras precisas. Están demasiado cerca del piso del instrumento para sostener una afirmación exacta. Los valores de 17 ms y 43 ms sí están cómodamente por encima de esa frontera.

La misma corrida muestra un máximo de 330 ms frente a un promedio de 0,62 ms. Una diferencia de ese tamaño es la firma característica de una pausa de recolección de basura o de la compilación JIT durante el calentamiento. Confirmarlo requiere métricas del servidor y corresponde al bloque de observabilidad.

## Valor de p99

Los scripts declaran un threshold de p99 menor a 800 ms y lo reportan como cumplido en los tres escenarios. Sin embargo, la configuración de `summaryTrendStats` del script incluye promedio, mínimo, mediana, máximo, p90 y p95, pero no p99, de modo que el valor numérico no aparece en los resúmenes generados.

Se sabe entonces que el p99 estuvo por debajo de 800 ms en las tres corridas, pero no cuánto exactamente. Recuperar esa cifra exige agregar `p(99)` a la lista y volver a ejecutar los escenarios.

## Correlación con métricas del servidor

Pendiente. Esta sección la completa Antonio con la comparación entre el p95 medido por k6 y el que reporta `http.server.requests` de Actuator, el conteo de hilos activos durante el pico, y la medición antes y después de incorporar un pool de conexiones.
