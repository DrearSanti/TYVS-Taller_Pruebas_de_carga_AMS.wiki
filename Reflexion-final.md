Cada integrante responde las tres preguntas desde su bloque de trabajo.

## Santiago Escobar — Ejecución, matriz y análisis

### ¿Qué métrica fue la más sensible y por qué?

El throughput, por un margen amplio. Entre los dos scripts, con el mismo hardware, el mismo número de usuarios virtuales y el mismo ambiente, la diferencia fue de ciento diez veces: 21 613 peticiones por segundo contra 196. Ninguna otra métrica se movió con esa amplitud ante un cambio de camino de código.

El percentil 95 fue notablemente menos sensible. Entre veinte y seiscientos usuarios virtuales pasó de 4 a 43 ms, once veces, mientras la carga se multiplicaba por treinta. Y llegó a 43 ms cuando el objetivo era 300, así que nunca se acercó a dar una señal de alarma.

Eso deja una lección que no esperaba. El p95 es la métrica sobre la que se escriben los SLO y la que decide si el gate del pipeline pasa, pero en esta campaña fue la que menos información aportó: se mantuvo en verde todo el tiempo, incluso cuando el throughput revelaba que un camino de código era dos órdenes de magnitud más lento que otro. Una prueba que solo mirara el p95 habría concluido que no hay nada que investigar.

### ¿Cuál fue el principal cuello de botella y cómo lo mitigaste?

El cuello de botella del sistema es la apertura de conexiones sin pool en `registerVoter`, que abre y destruye dos conexiones por petición. Lo detecté por comparación entre los dos scripts, pero no lo mitigué: la corrección con HikariCP y su medición corresponden al bloque de Antonio, y adelantarme habría invalidado su medición del antes.

El cuello de botella que sí tuve que resolver fue metodológico, y apareció antes de tener un solo número confiable. La primera corrida la hice con k6 y el servicio compitiendo por los mismos núcleos del portátil, que es exactamente el error que el material del curso documenta con el caso del p95 inflado a 8,3 ms.

Lo mitigué montando el servicio en una máquina virtual con dos núcleos y cuatro gigabytes propios, en una red virtual aislada, dejando k6 en el anfitrión. Luego medí el costo de esa decisión repitiendo el baseline en ambos ambientes: dos milisegundos adicionales por petición, sin pérdida de throughput.

Lo que más me sirvió de ese ejercicio fue entender por qué esos dos números juntos significan algo. Si la red virtual hubiera sido el cuello de botella, el throughput habría caído. Como no cayó y solo subió la latencia, supe que era un costo fijo de tránsito y no una limitación de capacidad. Dos métricas que por separado no dicen nada, juntas responden la pregunta.

### ¿Qué cambiarías del diseño para mejorar el rendimiento?

Del sistema, lo evidente es el pool de conexiones.

Del diseño de las pruebas, cambiaría el modelo de carga. Los tres escenarios que ejecutamos fijan usuarios simultáneos, y ese modelo tiene una propiedad que tardé en apreciar: cuando el sistema se pone lento, los usuarios virtuales esperan la respuesta antes de enviar la siguiente petición, así que le mandan menos carga justo cuando deberían mandarle más. El modelo se autorregula y suaviza la degradación que debería estar midiendo.

Eso pone en duda mi propia conclusión principal. Dije que el sistema escala bien porque la latencia creció de forma proporcional, pero esa proporcionalidad puede ser en parte un artefacto del modelo cerrado. El escenario de llegada constante que trae el script y que no alcancé a correr es el que resolvería la duda.

También cambiaría algo del procedimiento: automatizaría el ciclo de reiniciar el servicio, esperar a que responda y lanzar k6. Lo hice a mano cuatro veces, y en una de ellas casi corro un escenario contra una base sucia de la corrida anterior, lo que habría producido una tasa de fallo del cien por ciento sin que el servicio tuviera nada malo.

## Antonio Benítez — Observabilidad y defectos

Pendiente.

Preguntas a responder: qué métrica fue la más sensible y por qué, cuál fue el principal cuello de botella y cómo lo mitigaste, qué cambiarías del diseño para mejorar el rendimiento.

La sección debería apoyarse en la comparación entre el p95 de k6 y el de `http.server.requests` de Actuator, el conteo de hilos durante el pico, y la medición antes y después de incorporar el pool de conexiones. El taller pide además explicar por qué este defecto no apareció en los tres talleres anteriores sobre el mismo servicio.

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