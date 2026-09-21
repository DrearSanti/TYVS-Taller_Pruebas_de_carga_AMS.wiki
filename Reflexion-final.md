Reflexión de cada integrante

## Santiago Escobar — Ejecución, matriz y análisis

### ¿Qué métrica fue la más sensible y por qué?

La más sensible fue la tasa de resultado de negocio incorrecto, y la más engañosa fue el throughput.

La de negocio incorrecto se mantuvo en cero en las corridas válidas, pero cuando encadené tres escenarios sin reiniciar el servicio saltó al 1,97 % y luego al 19,58 %. El servicio no tenía nada malo: los identificadores de la corrida anterior seguían en la base y todo lo que esperaba VALID devolvió DUPLICATED. Ninguna métrica de latencia o de error HTTP lo habría detectado, porque todas esas respuestas fueron 200 OK y rápidas. Es la métrica que valida que el sistema responde lo correcto, y resultó ser también la que detecta que la prueba está mal armada.

El throughput fue el caso contrario. Al principio lo tomé como la métrica más reveladora: una diferencia de ciento diez veces entre los dos scripts me pareció la evidencia más clara del defecto de conexiones. Estaba equivocado. El script de votantes pausa 100 ms entre iteraciones y el de personas no, así que con veinte usuarios el primero no podía superar unas 196 peticiones por segundo, que es exactamente lo que medí. Los dos scripts golpean el mismo código, y la latencia casi igual en ambos lo delataba.

La lección que me quedo es que una métrica solo es tan buena como el conocimiento del instrumento que la produce. Antes de interpretar un número hay que saber qué lo fija.

### ¿Cuál fue el principal cuello de botella y cómo lo mitigaste?

El defecto más visible en el código es la apertura de conexiones sin pool en `registerVoter`, pero mis pruebas de carga no lograron aislar su costo, por la razón explicada en la respuesta anterior. Su corrección y su medición con métricas del servidor corresponden al bloque de Antonio.

El cuello de botella que sí tuve que resolver fue metodológico, y apareció antes de tener un solo número confiable. La primera corrida la hice con k6 y el servicio compitiendo por los mismos núcleos del portátil, que es exactamente el error que el material del curso documenta con el caso del p95 inflado a 8,3 ms.

Lo mitigué montando el servicio en una máquina virtual con dos núcleos y cuatro gigabytes propios, en una red virtual aislada, dejando k6 en el anfitrión. Luego medí el costo de esa decisión repitiendo el baseline en ambos ambientes: dos milisegundos adicionales por petición.

La separación tiene un límite que conviene reconocer: la máquina virtual comparte el procesador físico con el anfitrión, así que la competencia entre inyector y servidor se reduce pero no desaparece. Una separación completa exigiría dos equipos.

### ¿Qué cambiarías del diseño para mejorar el rendimiento?

Del sistema, lo evidente es el pool de conexiones.

Del diseño de las pruebas, cambiaría el modelo de carga. Los tres escenarios que ejecutamos fijan usuarios simultáneos, y ese modelo tiene una propiedad que tardé en apreciar: cuando el sistema se pone lento, los usuarios virtuales esperan la respuesta antes de enviar la siguiente petición, así que le mandan menos carga justo cuando deberían mandarle más. El modelo se autorregula y suaviza la degradación que debería estar midiendo.

Eso pone en duda mi propia conclusión principal. Dije que el sistema escala bien porque la latencia creció de forma proporcional, pero esa proporcionalidad puede ser en parte un artefacto del modelo cerrado. El escenario de llegada constante que trae el script y que no alcancé a correr es el que resolvería la duda.

Cambiaría también la pausa del script. Con 100 ms entre iteraciones, seiscientos usuarios virtuales ejercen mucha menos presión de la que sugiere la cifra, y es probable que esa sea la razón por la que el escenario de estrés no encontró el punto de saturación. Para una prueba de capacidad correría los escenarios sin pausa.

También cambiaría algo del procedimiento: automatizaría el ciclo de reiniciar el servicio, esperar a que responda y lanzar k6. Lo hice a mano varias veces, y en una de ellas encadené tres escenarios contra una base sucia de la corrida anterior, lo que disparó la tasa de resultado incorrecto sin que el servicio tuviera nada malo y me hizo perder esas corridas.

## Antonio Benítez — Observabilidad y defectos

### ¿Qué métrica fue la más sensible y por qué?

La latencia media del servidor medida minuto a minuto. Fue la única que mostró que el sistema sin pool se degradaba de forma continua bajo carga constante, pasando de 8 a 115 ms en el tramo sostenido. El resumen final de k6 promedia toda la corrida y esconde esa tendencia: un sistema que empieza muy rápido y termina lento produce mejores totales que uno estable, siempre que la prueba sea lo bastante corta.

La segunda métrica más reveladora no fue una sola sino una diferencia: la latencia según k6 menos la latencia según Actuator. Entre mis dos corridas la del servidor casi no cambió, de 37 a 44 ms, y la del cliente se duplicó, de 92 a 179 ms. Sin las dos vistas habría concluido que el pool empeoró la aplicación, cuando lo que empeoró fue el tiempo que las peticiones pasaban fuera de ella.

### ¿Cuál fue el principal cuello de botella y cómo lo mitigaste?

La CPU de la máquina virtual, saturada entre 93 y 100 % en ambas corridas. Lo que las métricas del servidor permitieron fue descartar las otras explicaciones: el pool no era el cuello porque ningún hilo esperaba conexión, y la recolección de basura tampoco, porque sus pausas nunca pasaron de 67 ms mientras había peticiones de varios segundos.

Mitigué el defecto de conexiones con HikariCP y el resultado no fue el que esperaba. Del lado del servidor eliminó la degradación progresiva y redujo los fallos a la cuarta parte; del lado del cliente la corrida salió con un 31 % menos de throughput. Esa caída tiene una explicación mecánica: el script pausa 100 ms por iteración, así que con 200 usuarios virtuales el throughput queda fijado por 200 / (100 ms + latencia del cliente). Con 179 ms de latencia eso da unas 720 peticiones por segundo, justo lo observado. El throughput bajó porque subió la latencia del cliente, y esa latencia se generó fuera de la aplicación.

La conclusión honesta es que el ambiente no me permitió separar el efecto del cambio del efecto del anfitrión, que comparte procesador con la VM. Lo documenté como un defecto del montaje (PERF-04) en lugar de forzar una conclusión sobre el pool.

### ¿Qué cambiarías del diseño para mejorar el rendimiento?

Del servicio, mantendría el pool: un sistema que se degrada con el tiempo bajo carga constante es más peligroso en producción que uno con menor throughput pico pero estable.

De la observabilidad, exportaría las métricas a Prometheus en lugar de consultarlas por HTTP. Los percentiles del servidor no quedaron disponibles por `/actuator/metrics`, y muestrear una vez por minuto pierde lo que pasa entre muestras, como las ráfagas de timeouts que ocurrieron en un solo segundo.

Del ambiente, correría k6 en una máquina física distinta. La VM tiene dos núcleos propios solo en el papel. Y mediría cada configuración varias veces: con una sola corrida por lado no sé cuánto de la diferencia es ruido.

### ¿Por qué este defecto no apareció en los talleres anteriores?

Porque no es un error de lógica. Con una petición a la vez, abrir una conexión nueva por operación devuelve el resultado correcto, y eso es lo único que verifican las pruebas unitarias y de integración. En ninguna de mis dos corridas el servicio devolvió un resultado de negocio equivocado: todos los fallos fueron timeouts.

Pero la lección de este bloque va un paso más allá: incluso bajo carga, el defecto no se ve en el número que se reporta al final. Aparece en la forma de la curva a lo largo del tiempo, y solo del lado del servidor. Una prueba de carga sin observabilidad detecta que algo es lento; con observabilidad se puede empezar a decir por qué, y también darse cuenta de cuándo no se puede decir.

## Mateo Ramírez — Integración continua, estructura y plan

### ¿Qué métrica fue la más sensible y por qué?

Desde mi bloque la respuesta es incómoda: ninguna de las cuatro métricas del gate fue sensible en el rango en que operamos. El p95 se quedó en 2 ms contra un umbral de 300, es decir en el 0,7 % del presupuesto de latencia. Las tres tasas de error quedaron en cero o cuatro órdenes de magnitud por debajo del límite.

Eso me obligó a separar dos cosas que había venido tratando como una sola. Una métrica puede moverse mucho y aun así no informar nada al gate. Entre el anfitrión y la máquina virtual el p95 se duplicó, de 2 a 4 ms: en términos relativos es el cambio más grande de toda la campaña, y en términos absolutos es invisible contra un umbral de 300 ms. La sensibilidad no es una propiedad de la métrica, es una relación entre la métrica y el umbral con el que se compara.

El throughput fue el caso opuesto y igual de instructivo. Dio prácticamente el mismo valor en tres máquinas distintas —196, 195 y 196 peticiones por segundo— no porque las tres tengan la misma capacidad, sino porque el script pausa cien milisegundos por iteración y veinte usuarios virtuales quedan topados en doscientas peticiones por segundo por construcción. En el escenario baseline el throughput no mide el sistema, mide el script.

### ¿Cuál fue el principal cuello de botella y cómo lo mitigaste?

El cuello de botella de mi bloque fue la duración del gate, y es un problema real: un pipeline que tarda media hora deja de ejecutarse, se vuelve opcional, y un gate opcional no es un gate.

Lo primero que encontré al adaptar la plantilla fue que declaraba correr sesenta segundos por escenario mediante `--duration 60s --vus 20`. Esas banderas no hacían nada. Cuando un script define `options.scenarios`, k6 las ignora y usa la definición interna, así que cada paso corría los cinco minutos completos del baseline, no sesenta segundos. El flujo tardaba el doble de lo que su propia documentación afirmaba, y nadie lo habría notado sin abrir el log.

Lo mitigé en dos frentes. Quité las banderas, para que el archivo diga lo que hace. Y reduje el pull request a un solo script en lugar de dos: `register_voter_k6.js` valida latencia y resultado de negocio, mientras que `register_person_k6.js` solo verifica que el cuerpo diga VALID, de modo que el primero es estrictamente más exigente y el segundo no agregaba cobertura. El pipeline pasó de unos doce minutos a cinco cuarenta.

Lo que no pude mitigar es el piso. Cinco minutos es la duración del escenario baseline tal como está escrito en el script, y acortarlo exigiría agregar un escenario nuevo. Decidí no hacerlo: un escenario más corto es un gate que cubre un rango de carga distinto del que documentamos, y prefería un pipeline honesto de cinco minutos a uno rápido que midiera otra cosa.

El segundo obstáculo fue de coordinación y no técnico. El pipeline solo produce evidencia si está en la rama principal antes de que alguien abra un pull request, porque una rama creada antes de que el workflow existiera no lo dispara. Eso impuso un orden entre los tres bloques que había que respetar una sola vez y que después deja de importar.

### ¿Qué cambiarías del diseño para mejorar el rendimiento?

Del gate, agregaría `p(99)` a `summaryTrendStats`. Hoy el umbral de p99 se evalúa y se reporta cumplido, pero el valor no aparece en el resumen porque la lista de estadísticas del script no lo incluye. Tenemos un umbral sobre una cifra que no publicamos, lo cual permite aprobar pero no diagnosticar.

Del criterio del gate, mediría la varianza antes de tocar los umbrales. La decisión de dejarlos en el SLO fue correcta pero está fundada en una sola muestra del runner. Con diez corridas del baseline se sabría cuánto se mueve ese entorno, y solo entonces tendría sentido discutir si un umbral más estrecho es viable. Ajustar un umbral sin conocer la dispersión del entorno es adivinar con apariencia de rigor.

Agregaría también un reporte de regresión que compare cada corrida contra el baseline versionado y publique la variación porcentual como información, sin hacer fallar la construcción. Eso le da al revisor la señal que el gate de SLO no puede dar, sin el ruido de fallos rojos por variación normal.

Y cambiaría algo de la documentación, no del código. Los comandos del procedimiento estaban escritos para la consola de Windows, y al ejecutarlos en Git Bash la barra invertida de una ruta se interpretó como carácter de escape y creó una carpeta con el nombre equivocado. El comando era correcto; el supuesto sobre la terminal no estaba escrito en ninguna parte. Un procedimiento reproducible tiene que declarar en qué intérprete se ejecuta, o usar una sintaxis que funcione en los tres.

### Verificación de reproducibilidad

Antes de cerrar el bloque probé el procedimiento como lo haría alguien ajeno al grupo: cloné el repositorio en una carpeta nueva y seguí el README sin usar nada que ya supiera. Lo hice desde macOS, mientras que el procedimiento original se escribió desde Windows, y esa diferencia fue la que produjo casi todos los hallazgos.

Aparecieron cinco. El bloqueante fue que la instalación de k6 estaba documentada solo con `winget`, de modo que en macOS o Linux no se pasa del primer requisito. El más serio fue otro: ejecutar cualquier escenario sobrescribe `perf/results/summary-voters-<escenario>.json`, que es un archivo versionado con los resultados oficiales de la campaña. Alguien que siga el documento y luego haga `git add .` reemplaza una medición real por una corrida de prueba, sin ninguna advertencia. Los otros tres fueron menores: la versión de k6 exigida sin decir cómo obtenerla, la instrucción de usar una segunda terminal escondida en un comentario, y la ausencia de aviso sobre la duración de la primera compilación.

La verificación dejó además un resultado útil para el equipo. La corrida local se hizo con k6 2.2.0, dos versiones mayores por encima de la 0.49.0 que fija el pipeline, y los scripts funcionaron sin modificaciones: 58 180 peticiones, p95 de 3 ms, cero resultados de negocio incorrectos y los cuatro thresholds cumplidos. El resumen generado tiene las mismas claves de primer nivel que los archivos versionados, así que la compatibilidad entre versiones está confirmada en lo que el análisis necesita.

Eso da un cuarto ambiente de medición, y los cuatro coinciden: entre 58 180 y 58 948 peticiones, menos del 1,5 % de diferencia, en cuatro máquinas con tres sistemas operativos distintos. Es la confirmación más clara de que el techo de throughput del escenario baseline lo impone la pausa de cien milisegundos del script y no la capacidad del servicio.

La prueba tiene un límite que conviene declarar: el repositorio local de Maven y el gestor de paquetes ya estaban poblados de trabajo anterior, así que lo que validé fue el repositorio, no una máquina limpia. En un equipo recién instalado el paso de compilación tardaría varios minutos en lugar de uno.
