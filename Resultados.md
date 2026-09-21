Todas las corridas de esta página se ejecutaron el 19 de septiembre de 2026 con el script `register_voter_k6.js` contra el servicio alojado en la máquina virtual, salvo donde se indique lo contrario.

## Matriz de pruebas de rendimiento

| Escenario | Modelo | Duración | SLO | Peticiones | p95 | Negocio incorrecto | Resultado | Artefacto |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline | Cerrado, 20 VUs constantes | 5 min | p95 ≤ 300 ms | 58 357 | 4 ms | 0 | Cumple | `perf/results/baseline.json` |
| Carga | Cerrado, rampa 0→200 VUs | 14 min | p95 ≤ 300 ms | 1 338 920 | 17 ms | 0 | Cumple | `perf/results/load.json` |
| Estrés | Cerrado, rampa 200→600 VUs | 10 min | error < 1 % | 2 190 256 | 43 ms | 0,0000457 % | Cumple | `perf/results/stress.json` |

Los cuatro thresholds definidos en el script quedaron en verde en los tres escenarios.

## Comparación contra el baseline

| Escenario | VUs | Peticiones | Throughput medio | p95 | Variación del p95 | Variación del throughput (fijada por la pausa del script) |
| --- | --- | --- | --- | --- | --- | --- |
| Baseline | 20 | 58 357 | 195 req/s | 4 ms | referencia | referencia |
| Carga | hasta 200 | 1 338 920 | 1 594 req/s | 17 ms | +325 % | +718 % |
| Estrés | hasta 600 | 2 190 256 | 3 650 req/s | 43 ms | +975 % | +1 772 % |

El throughput medio se calculó dividiendo el total de peticiones entre la duración completa del escenario, por lo que incluye los tramos de rampa y no solo el nivel sostenido. Es una cifra conservadora: el throughput en el tramo estable fue mayor.

La columna de throughput debe leerse con cuidado. El script de votantes pausa 100 ms entre iteraciones, de modo que en un modelo cerrado cada usuario virtual puede enviar como máximo unas diez peticiones por segundo. El throughput de cada escenario queda determinado casi por completo por el número de usuarios y esa pausa, y su crecimiento de un escenario a otro es consecuencia del diseño del script, no una medida de la capacidad del servicio.

La señal útil es la latencia. Con veinte usuarios el p95 fue de 4 ms, con doscientos de 17 ms y con seiscientos de 43 ms. En los tres casos la latencia quedó muy por debajo de la pausa de 100 ms, lo que significa que el servicio respondió siempre antes de que el usuario virtual quisiera enviar la siguiente petición. Esa es la verdadera evidencia de que el servicio no llegó a saturarse: si lo hubiera hecho, la latencia habría crecido hasta ser comparable con la pausa o superarla, y el throughput habría quedado por debajo del techo que impone el script.

En ninguna corrida se llegó cerca del SLO de 300 ms. Con 600 usuarios virtuales, el p95 se quedó en el 14 % del presupuesto de latencia disponible.

---
### Captura de pantalla de la salida de k6 al finalizar el escenario baseline
<img src="https://github.com/user-attachments/assets/fae1604d-101d-4242-b62d-19988d1fbd7b" width="700">

Veinte usuarios virtuales constantes durante cinco minutos produjeron 58 357 peticiones, equivalentes a 195 por segundo. Esa cifra no mide la capacidad del servicio: con una pausa de 100 ms por iteración, el techo teórico del escenario es de 20 / (0,1 + latencia) ≈ 196 peticiones por segundo, y el resultado coincide con él. Lo que sí indica es que la latencia fue lo bastante baja como para no restarle throughput al escenario.

El percentil 95 de 4 ms representa el 1,3 % del presupuesto de latencia de 300 ms. Las cuatro validaciones del script quedaron en verde.

La tasa de resultado de negocio incorrecto fue de cero sobre 58 357 peticiones. Este dato tiene más peso del que aparenta: no significa solo que el servicio respondió, sino que respondió lo correcto en las seis clases de equivalencia del dataset, incluidos los dos valores límite que separan las clases más fáciles de confundir. La regla de edad distinguió correctamente el caso de 120 años, que debe aceptarse, del de 121, que debe rechazarse. Bajo carga ligera esto es lo esperable, y su valor está en servir de referencia: cualquier aparición de resultados incorrectos en los escenarios siguientes sería atribuible a la carga y no a un error de la lógica.

### Captura de pantalla de la salida de k6 al finalizar el escenario load
<img src="https://github.com/user-attachments/assets/fe7280bd-2e0a-41c7-9ff9-30693c26fabe" width="700">

Rampa de cero a doscientos usuarios virtuales en dos minutos, diez sosteniendo y dos de descenso. Resultado: 1 338 920 peticiones a 1 594 por segundo de promedio, p95 de 17 ms y cero resultados de negocio incorrectos. Los cuatro thresholds en verde.

Frente al baseline, diez veces más usuarios elevaron el p95 de 4 a 17 ms. El throughput promedio de 1 594 peticiones por segundo queda por debajo del techo de 200 usuarios con pausa de 100 ms porque incluye los tramos de rampa, y no aporta información sobre la capacidad del servicio. La latencia, en cambio, se mantuvo muy por debajo de la pausa entre iteraciones: el servicio respondió siempre antes de que el siguiente envío estuviera programado, lo que descarta encolamiento.

Con 17 ms contra un objetivo de 300 ms, el sistema consume el 5,7 % de su presupuesto de latencia atendiendo la demanda esperada. Cumple el SLO con holgura.

Conviene matizar la conclusión: el escenario usa modelo cerrado, donde cada usuario virtual espera la respuesta antes de enviar la siguiente petición. Si el servicio se degrada, recibe menos carga en lugar de más, de modo que esta medición describe el comportamiento bajo carga autorregulada y no bajo carga acumulada como la del tráfico real.

El detalle del resumen aporta dos datos que el reporte en pantalla redondea. El p95 real fue de 17,26 ms, y el máximo alcanzó 265,66 ms frente a un promedio de 6,96 ms. Una petición que tarda cuarenta veces más que el promedio, en una corrida sin errores y con el p95 estable, no es congestión generalizada. La hipótesis inicial fue una pausa de recolección de basura; las métricas del servidor de la sección final matizan esa explicación. Queda por debajo del SLO de 300 ms, pero señala dónde mirar con métricas del servidor.

### Captura de pantalla de la salida de k6 al finalizar el escenario stress
<img src="https://github.com/user-attachments/assets/2cc026ee-45c0-4f4f-b209-766b1b59dc77" width="700">

Rampa de doscientos a seiscientos usuarios virtuales en cinco minutos, sosteniendo tres. Resultado: 2 190 256 peticiones a 3 650 por segundo de promedio, p95 de 43 ms y una tasa de resultado incorrecto de 0,0000457 %, equivalente a una petición fallida. Los cuatro thresholds en verde.

Multiplicando la carga por treinta respecto al baseline, el p95 pasó de 4 a 43 ms. Con 43 ms frente a un objetivo de 300 ms, el sistema consumió el 14 % del presupuesto de latencia, y la latencia siguió por debajo de la pausa de 100 ms del script. El escenario no encontró el punto de saturación que buscaba, y con esa pausa es poco probable que pudiera encontrarlo: seiscientos usuarios que esperan 100 ms entre peticiones generan mucha menos presión de la que sugiere la cifra.

El único error merece atención por su instante, no por su magnitud. El marcador [0002] sitúa el timeout a los dos segundos de arrancar, con la carga en su nivel más bajo del escenario, no en el pico de seiscientos usuarios. Apunta al arranque en frío de la máquina virtual de Java: código aún interpretado, compilador JIT sin optimizar las rutas calientes, estructuras internas vacías. La implicación práctica es que el servicio es más vulnerable durante sus primeros segundos que bajo carga sostenida.

Ese hallazgo solo aparece si se examina el tipo de error. Una tasa del 0,0000457 % está cuatro órdenes de magnitud por debajo del umbral del 1 %, de modo que una revisión limitada a la tasa habría concluido que no ocurrió nada.

## El único error en las corridas de la matriz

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

La latencia p95 se duplicó, de 2 a 4 ms. Los dos milisegundos adicionales corresponden al tránsito por VMnet1: en el anfitrión la petición no salía de la máquina, y en el montaje con máquina virtual atraviesa una red virtual.

El throughput prácticamente idéntico no permite concluir nada sobre la red, porque está fijado por la pausa de 100 ms del script: una diferencia de 2 ms en la latencia solo puede moverlo alrededor de un 2 %. Lo que sí se puede afirmar es que el costo del aislamiento en latencia fue pequeño y conocido.

Debe tenerse presente que la máquina virtual y el anfitrión comparten el mismo procesador físico. El aislamiento reserva núcleos virtuales para el servicio, pero no elimina por completo la competencia por la CPU entre k6 y el servidor. Las mediciones del bloque de observabilidad muestran ese efecto residual.

## Contraste entre los dos scripts

Al comienzo de la campaña se ejecutó una corrida con `register_person_k6.js`. Se conserva en `perf/results/summary-baseline.json` y no forma parte de la matriz oficial.

| Script | Ambiente | VUs | Peticiones | Throughput | p95 |
| --- | --- | --- | --- | --- | --- |
| register_person_k6.js | Anfitrión, loopback | 20 | 6 484 046 | 21 613 req/s | 1,64 ms |
| register_voter_k6.js | Anfitrión, loopback | 20 | 58 920 | 196 req/s | 2 ms |

La diferencia de ciento diez veces en throughput no se debe al código del servicio. Los dos scripts envían peticiones al mismo endpoint, `POST /register`, y ejercitan el mismo camino, incluidas las dos conexiones que abre `registerVoter` por petición. Lo que cambia es la pausa: el script de votantes espera 100 ms entre iteraciones y el de personas no espera. Con veinte usuarios, el primero tiene un techo de unas 196 peticiones por segundo, que es lo medido; el segundo queda limitado solo por la velocidad del servicio y del inyector.

El dato que lo confirma está en la misma tabla: la latencia por petición fue casi igual en ambos casos, 1,64 ms frente a 2 ms. Si el acceso a la base hiciera un camino cien veces más lento que otro, la diferencia aparecería en la latencia.

Esta comparación, por tanto, no es evidencia del defecto de conexiones. Lo que ilustra es otra cosa, útil por sí misma: en un modelo cerrado, el tiempo de pausa del script puede dominar el throughput por completo, y una cifra de peticiones por segundo sin conocer la pausa no dice nada sobre la capacidad del sistema. La evaluación del defecto de conexiones se hace con métricas del servidor en la sección Correlación con métricas del servidor.

Ambos scripts exponen la pausa como parámetro: `SLEEP_MS` vale 0 por defecto en `register_person_k6.js` y 100 en `register_voter_k6.js`, y puede sobrescribirse con `--env SLEEP_MS` al ejecutar k6.

## Observación sobre la resolución de las mediciones

La corrida de personas reporta un mínimo de 0 ms en la duración de las peticiones y en la duración de las iteraciones. Eso indica que la medición topó contra la resolución del reloj del sistema en Windows, que ronda el milisegundo.

En consecuencia, los valores de p95 de 2 ms y 4 ms deben leerse como órdenes de magnitud y no como cifras precisas. Están demasiado cerca del piso del instrumento para sostener una afirmación exacta. Los valores de 17 ms y 43 ms sí están cómodamente por encima de esa frontera.

La misma corrida muestra un máximo de 330 ms frente a un promedio de 0,62 ms. La hipótesis inicial fue una pausa de recolección de basura o la compilación JIT durante el calentamiento. Confirmarlo requiere métricas del servidor y corresponde al bloque de observabilidad.

## Valor de p99

Los scripts declaran un threshold de p99 menor a 800 ms y lo reportan como cumplido en los tres escenarios. Sin embargo, la configuración de summaryTrendStats del script incluye promedio, mínimo, mediana, máximo, p90 y p95, pero no p99, de modo que el valor numérico no aparece en los resúmenes generados.

Extracto de perf/results/load.json que evidencia ambas cosas:

```json
"http_req_duration{status:200}": {
  "values": {
    "avg": 6.960759653377343,
    "min": 0,
    "med": 5.5144,
    "max": 265.6568,
    "p(90)": 13.9439,
    "p(95)": 17.2577
  },
  "thresholds": {
    "p(95)<300": { "ok": true },
    "p(99)<800": { "ok": true }
  }
}
```

El threshold aparece evaluado y cumplido, pero el percentil no figura entre los valores publicados. k6 lo calcula internamente para decidir si el umbral se cruza, sin incluirlo en el resumen.

Se sabe entonces que el p99 estuvo por debajo de 800 ms en las tres corridas, pero no cuánto exactamente. Recuperar la cifra exige agregar p(99) a summaryTrendStats y volver a ejecutar los escenarios.

## Valor de p99

Los scripts declaran un threshold de p99 menor a 800 ms y lo reportan como cumplido en los tres escenarios. Sin embargo, la configuración de summaryTrendStats del script incluye promedio, mínimo, mediana, máximo, p90 y p95, pero no p99, de modo que el valor numérico no aparece en los resúmenes generados.

Extracto de perf/results/load.json que evidencia ambas cosas:

```json
"http_req_duration{status:200}": {
  "values": {
    "avg": 6.960759653377343,
    "min": 0,
    "med": 5.5144,
    "max": 265.6568,
    "p(90)": 13.9439,
    "p(95)": 17.2577
  },
  "thresholds": {
    "p(95)<300": { "ok": true },
    "p(99)<800": { "ok": true }
  }
}
```

El threshold aparece evaluado y cumplido, pero el percentil no figura entre los valores publicados. k6 lo calcula internamente para decidir si el umbral se cruza, sin incluirlo en el resumen.

Se sabe entonces que el p99 estuvo por debajo de 800 ms en las tres corridas, pero no cuánto exactamente. Recuperar la cifra exige agregar p(99) a summaryTrendStats y volver a ejecutar los escenarios.

## Correlación con métricas del servidor

Las mediciones de esta sección son de Antonio Benítez y se tomaron en un ambiente distinto al de la matriz: VM con Ubuntu Server 24.04.4, 2 vCPU y 4 GB de RAM sobre otro equipo anfitrión, en la red 192.168.231.0/24. Sus números absolutos no son comparables con los de la matriz; lo que importa es la comparación interna entre sus dos corridas del escenario `load`, una sin pool de conexiones y otra con HikariCP, ambas con el servicio recién reiniciado.

### Cómo se midió

Durante cada corrida, el script `perf/scripts/capturar_actuator.ps1` consultó Actuator una vez por minuto y guardó cada respuesta en `perf/results/actuator-{fase}/`.

| Métrica | Qué indica |
| --- | --- |
| `http.server.requests` (uri `/register`) | Conteo, tiempo total y máximo reciente de las peticiones, medidos dentro de la aplicación |
| `tomcat.threads.busy` | Hilos de Tomcat atendiendo una petición en ese instante |
| `jvm.threads.live` | Hilos totales de la JVM |
| `jvm.gc.pause` | Pausas de recolección de basura |
| `process.cpu.usage` | Uso de CPU del proceso Java |
| `hikaricp.connections.active` / `pending` | Conexiones del pool en uso e hilos esperando una. Consultadas a mano durante el pico de la corrida con pool; el script de captura no las incluía en esa corrida |

El servicio se lanzó con `--management.endpoints.web.exposure.include=health,metrics` y `--server.tomcat.mbeanregistry.enabled=true`, sin modificar código. La segunda opción es la que publica las métricas de hilos de Tomcat, que vienen desactivadas por defecto.

La comparación que se buscaba era entre el p95 de k6 y el del servidor, pero la métrica de percentiles no quedó disponible a través de `/actuator/metrics` pese a configurarse. Por eso la comparación se hace sobre la latencia media, calculada como tiempo total entre conteo. `perf/scripts/resumen_actuator.ps1` convierte las muestras acumuladas en valores por minuto.

### Cliente frente a servidor

| | Sin pool | Con pool |
| --- | --- | --- |
| Peticiones | 742 489 | 513 233 |
| Throughput medio | 884 req/s | 611 req/s |
| p95 según k6 | 294,6 ms | 384,5 ms |
| Latencia media según k6 | 91,5 ms | 178,7 ms |
| Latencia media según Actuator | 37,4 ms | 44,1 ms |
| Tiempo fuera de la aplicación | ~54 ms | ~135 ms |

k6 mide desde que envía la petición hasta que recibe la respuesta. Actuator mide desde que la petición entra al controlador hasta que sale. La diferencia es todo lo demás: la red, la cola de conexiones de Tomcat, y el tiempo que k6 o la VM pasan esperando CPU.

Entre las dos corridas, la latencia del servidor casi no cambió y la del cliente se duplicó. Mirando solo k6, la conclusión sería que el pool empeoró la aplicación; mirando ambas, lo que empeoró fue el tiempo fuera de ella, que no depende del código modificado. Por eso las conclusiones sobre el pool se apoyan en la columna del servidor.

### Evolución en el tiempo

Muestras del tramo sostenido de 200 usuarios virtuales:

| Minuto | Sin pool: req/s | Sin pool: latencia servidor | Con pool: req/s | Con pool: latencia servidor |
| --- | --- | --- | --- | --- |
| 3 | 1 276 | 8,3 ms | 611 | 69,9 ms |
| 6 | 1 029 | 38,4 ms | 672 | 52,2 ms |
| 9 | 988 | 41,7 ms | 699 | 43,5 ms |
| 11 | 938 | 49,8 ms | 726 | 38,9 ms |

Sin pool, el sistema arranca con el doble de throughput y se degrada minuto a minuto bajo carga constante; hacia el final del tramo sostenido la latencia del servidor llegó a 115 ms. Con pool, arranca más lento y se mantiene estable. Las curvas se cruzan cerca del minuto 11.

El resumen de k6 promedia toda la corrida y esconde por completo esa diferencia de forma: un sistema que empieza muy rápido y termina lento puede producir mejores totales que uno estable, siempre que la prueba sea lo bastante corta.

### Hilos y CPU

En reposo la JVM tenía 21 hilos vivos; en el pico, 152. Los hilos de Tomcat ocupados oscilaron entre 15 y 102 sin pool y entre 20 y 142 con pool, siempre por debajo del máximo de 200. La CPU del proceso estuvo entre 93 y 100 % en el tramo sostenido de ambas corridas.

Durante el pico de la corrida con pool, el pool tenía 7 de sus 20 conexiones activas y ningún hilo esperando. Como esa espera ocurre dentro del controlador y quedaría incluida en la latencia del servidor, que se mantuvo baja, el pool no fue el cuello de botella.

Consultas manuales durante el pico de la corrida sin pool:

```
GET /actuator/metrics/tomcat.threads.busy  →  20.0
GET /actuator/metrics/jvm.threads.live     →  152.0
GET /actuator/metrics/process.cpu.usage    →  0.9831716491783805
```

Consultas manuales durante el pico de la corrida con pool:

```
GET /actuator/metrics/tomcat.threads.busy           →  64.0
GET /actuator/metrics/process.cpu.usage             →  1.0
GET /actuator/metrics/hikaricp.connections.active   →  7.0
GET /actuator/metrics/hikaricp.connections.pending  →  0.0
```

Las respuestas completas en JSON de cada minuto están en `perf/results/actuator-antes/` y `perf/results/actuator-despues/`.

### Timeouts que el servidor no vio

El script corta cada petición a los 2 000 ms. La corrida con pool registró 44 timeouts, 37 de ellos entre los segundos 620 y 621. En ese minuto, la latencia máxima medida por el servidor fue de unos 1,4 s.

Si el servidor nunca tardó más de 1,4 s y el cliente esperó más de 2 s, esas peticiones se demoraron antes de llegar al controlador: en la cola de Tomcat, o con la VM sin tiempo de CPU. Que casi cuarenta fallaran en el mismo segundo indica un congelamiento general y no una lentitud pareja.

La corrida sin pool muestra el caso opuesto: el máximo de k6 fue 2 018 ms, pegado al timeout, mientras el servidor registró peticiones de hasta 4 099 ms. Son peticiones que el cliente abandonó y que el servidor siguió procesando. Esa corrida tuvo 175 fallos, contra 44 con pool.

### La recolección de basura no explica la cola larga

En ninguna de las dos corridas una pausa de GC superó los 67 ms, y el tiempo total en GC fue de alrededor de medio segundo por minuto. En las mismas corridas hubo peticiones de 2 a 4 segundos.

Esto matiza la hipótesis planteada arriba, en el análisis del escenario `load` y en la observación sobre la resolución de las mediciones, que atribuía los máximos aislados a pausas de GC. En este ambiente las pausas existen pero son demasiado cortas para producir los valores extremos, que se explican mejor por espera de CPU. No se puede afirmar lo mismo de las corridas de la matriz, que se hicieron en otro equipo y sin métricas del servidor.

### Antes y después del pool

El detalle completo está en `defectos.md`, PERF-01. Del lado del servidor, el pool eliminó la degradación progresiva y redujo los fallos de 175 a 44, con una latencia media casi igual. Del lado del cliente, la corrida con pool tuvo menos throughput y cruzó el threshold de p95, pero esa diferencia ocurrió fuera de la aplicación y no se puede atribuir al cambio con este montaje: la VM y k6 comparten el procesador físico del anfitrión (PERF-04).

Cada configuración se midió una sola vez, así que no hay estimación de la variación entre corridas.

La corrección pasó el gate del pipeline antes de integrarse a `master`: el escenario baseline corrió sobre la rama `feature/observabilidad` con los cuatro thresholds en verde.

<img width="944" height="388" alt="image" src="https://github.com/user-attachments/assets/ddbe06a3-3a28-4296-b57a-2004fe502d20" />
