## El sistema cumple el SLO con holgura en el rango probado

Con seiscientos usuarios virtuales, el percentil 95 se quedó en 43 ms frente a un objetivo de 300 ms. Es el 14 % del presupuesto de latencia. La tasa de error se mantuvo cuatro órdenes de magnitud por debajo del umbral del 1 %.

La conclusión honesta de esto no es que el sistema sea excelente, sino que no llegamos a su límite. Una prueba de estrés cuyo propósito es encontrar el punto de saturación y que termina sin encontrarlo dejó una pregunta abierta, no una respondida.

## El crecimiento de la latencia es proporcional, no explosivo

Multiplicando la carga por treinta, el throughput creció casi dieciocho veces y la latencia p95 once veces. Esa proporcionalidad es la firma de un sistema que reparte capacidad entre clientes, no de uno que se está ahogando.

Un sistema saturado se comporta distinto: el throughput deja de crecer aunque se agreguen usuarios, y la latencia sube de forma abrupta porque las peticiones empiezan a acumularse en cola. Nada de eso aparece en nuestras mediciones.

## El defecto de conexiones existe y es medible, pero no llegó a doler

La comparación entre los dos scripts es la evidencia más clara de toda la campaña: sobre el mismo hardware y con los mismos veinte usuarios, el endpoint que abre dos conexiones nuevas por petición atiende ciento diez veces menos tráfico que el que no lo hace.

Ese es un costo enorme en términos relativos. En términos absolutos, sin embargo, 3 650 peticiones por segundo bajo estrés siguen siendo muchas más de las que el SLO de referencia exige, que es de cien por segundo.

La lectura correcta es que el defecto limita la capacidad máxima del sistema sin comprometer el cumplimiento del objetivo en el rango probado. Es deuda técnica, no un incidente.

## Un modelo cerrado esconde parte de la degradación

Los tres escenarios ejecutados fijan usuarios simultáneos, no tasa de llegada. Eso implica que cuando el sistema tarda más en responder, los usuarios virtuales esperan más y envían menos carga. El modelo se autorregula justo cuando debería presionar.

Por tanto, los resultados describen el comportamiento del sistema bajo carga que se adapta a su velocidad, no bajo carga que se le acumula. El tráfico real se parece más a lo segundo.

Esta es la limitación más relevante de nuestras mediciones, y la razón por la que la conclusión anterior sobre el defecto de conexiones debe tomarse como provisional.

## El aislamiento del inyector costó dos milisegundos y valió la pena

Separar el generador de carga del sistema bajo prueba agregó 2 ms de latencia por petición y no cambió el throughput. A cambio, eliminó la posibilidad de que los números estuvieran contaminados por la competencia entre ambos procesos por la misma CPU.

Es un intercambio favorable: un costo fijo, conocido y cuantificado, a cambio de eliminar una fuente de error de magnitud desconocida.

## El único error apareció donde no se esperaba

El timeout de la corrida de estrés no ocurrió en el pico de seiscientos usuarios sino a los dos segundos de arrancar, con la carga todavía en su nivel más bajo del escenario.

Esto sugiere que el sistema es más frágil durante su arranque que bajo carga sostenida, lo cual tiene implicaciones prácticas: un despliegue que reciba tráfico inmediatamente después de levantar el proceso es más riesgoso que uno que reciba el mismo tráfico diez minutos después.

## Lo que las pruebas de carga vieron y las otras no

Este taller es el cuarto de una serie sobre el mismo servicio. Las pruebas unitarias, de integración y de sistema pasaron sin señalar nada del comportamiento descrito aquí.

La razón es estructural. El defecto de las conexiones no es un error de lógica: con un solo usuario, abrir una conexión nueva por operación funciona perfectamente y devuelve el resultado correcto. Una prueba unitaria verifica que la respuesta sea la esperada, y lo es. Una prueba de integración verifica que el servicio hable bien con la base, y habla bien.

Lo que ninguna de las dos pregunta es cuánto cuesta esa operación cuando se repite miles de veces por segundo. Esa pregunta solo tiene sentido bajo carga, y por eso solo una prueba de carga puede responderla.

La contrapartida es igual de importante: la prueba de carga detectó el síntoma pero no explica la causa. Saber que un camino de código es ciento diez veces más lento que otro no dice por qué. Eso exige métricas del servidor, y es el tema del bloque de observabilidad.

## Las métricas del servidor cambiaron la lectura del defecto

Con Actuator muestreado minuto a minuto, el defecto de conexiones resultó distinto de lo que sugería la prueba de carga sola. Sin pool, la latencia del servidor no es alta desde el principio: crece de forma continua bajo carga constante, de 8 a 115 ms en el tramo sostenido del escenario `load`. Con pool, se mantiene estable entre 40 y 55 ms.

Es decir, el costo de abrir conexiones no aparece como una lentitud fija por petición sino como una degradación que se acumula con el tiempo. Una prueba corta la subestima, y un resumen agregado la esconde por completo. El escenario de resistencia, que se descartó por su duración, es justamente el que mejor la habría mostrado.

Las mismas métricas descartaron la recolección de basura como causa de los máximos aislados, y mostraron que buena parte de la latencia medida por k6 ocurre fuera de la aplicación. El detalle está en [Resultados](Resultados) y en `defectos.md`.
