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

## Mateo Ramírez — Integración continua, estructura y plan

Pendiente.

Preguntas a responder: qué métrica fue la más sensible y por qué, cuál fue el principal cuello de botella y cómo lo mitigaste, qué cambiarías del diseño para mejorar el rendimiento.

La sección debería apoyarse en el diseño de los gates del pipeline, la decisión de qué escenarios corren en cada solicitud de integración y cuáles quedan bajo demanda, y el manejo del arranque del servicio dentro del flujo de integración continua.
