## El sistema cumple el SLO con holgura en el rango probado

Con seiscientos usuarios virtuales, el percentil 95 se quedó en 43 ms frente a un objetivo de 300 ms. Es el 14 % del presupuesto de latencia. La tasa de error se mantuvo cuatro órdenes de magnitud por debajo del umbral del 1 %.

La conclusión honesta de esto no es que el sistema sea excelente, sino que no llegamos a su límite. Una prueba de estrés cuyo propósito es encontrar el punto de saturación y que termina sin encontrarlo dejó una pregunta abierta, no una respondida.

## El servicio respondió siempre antes de la siguiente petición

El p95 pasó de 4 a 17 y a 43 ms mientras la carga subía de veinte a seiscientos usuarios. En los tres escenarios esa latencia quedó muy por debajo de la pausa de 100 ms que el script inserta entre peticiones, de modo que el servicio nunca acumuló trabajo pendiente.

El throughput no sirve para sostener esta conclusión. Con esa pausa, cada escenario tiene un techo de peticiones por segundo fijado por el número de usuarios, y las cifras medidas se ajustan a ese techo. Su crecimiento de un escenario a otro es una consecuencia del diseño del script.

## El defecto de conexiones existe en el código, pero las pruebas de carga no lo aislaron

`registerVoter` abre dos conexiones nuevas por petición sin pool, y eso es un defecto de diseño identificable leyendo el código. Lo que no logramos fue medir su costo con las pruebas de carga.

La comparación inicial entre los dos scripts parecía mostrar una diferencia de ciento diez veces, pero los dos golpean el mismo endpoint y el mismo código: la diferencia se debía a que uno pausa 100 ms entre iteraciones y el otro no. La latencia por petición, casi igual en ambos, lo confirma.

El efecto real del pool se midió con métricas del servidor, y se describe en la última sección de esta página.

## Un modelo cerrado esconde parte de la degradación

Los tres escenarios ejecutados fijan usuarios simultáneos, no tasa de llegada. Eso implica que cuando el sistema tarda más en responder, los usuarios virtuales esperan más y envían menos carga. El modelo se autorregula justo cuando debería presionar.

Por tanto, los resultados describen el comportamiento del sistema bajo carga que se adapta a su velocidad, no bajo carga que se le acumula. El tráfico real se parece más a lo segundo.

Esta es la limitación más relevante de nuestras mediciones, junto con la pausa de 100 ms del script, y la razón por la que la conclusión sobre la holgura del servicio debe tomarse como provisional.

## El aislamiento del inyector redujo la contaminación, sin eliminarla

Separar el generador de carga del sistema bajo prueba agregó 2 ms de latencia por petición. A cambio, el servicio dejó de competir directamente con k6 por los mismos núcleos del sistema operativo.

La separación no es completa. La máquina virtual y el anfitrión comparten el procesador físico, y las mediciones del bloque de observabilidad muestran un efecto residual. El intercambio sigue siendo favorable, pero la conclusión correcta es que la contaminación se redujo, no que se eliminó.

## El único error apareció donde no se esperaba

El timeout de la corrida de estrés no ocurrió en el pico de seiscientos usuarios sino a los dos segundos de arrancar, con la carga todavía en su nivel más bajo del escenario.

Esto sugiere que el sistema es más frágil durante su arranque que bajo carga sostenida, lo cual tiene implicaciones prácticas: un despliegue que reciba tráfico inmediatamente después de levantar el proceso es más riesgoso que uno que reciba el mismo tráfico diez minutos después.

## Lo que las pruebas de carga vieron y las otras no

Este taller es el cuarto de una serie sobre el mismo servicio. Las pruebas unitarias, de integración y de sistema pasaron sin señalar nada del comportamiento descrito aquí.

La razón es estructural. El defecto de las conexiones no es un error de lógica: con un solo usuario, abrir una conexión nueva por operación funciona perfectamente y devuelve el resultado correcto. Una prueba unitaria verifica que la respuesta sea la esperada, y lo es. Una prueba de integración verifica que el servicio hable bien con la base, y habla bien.

Lo que ninguna de las dos pregunta es cuánto cuesta esa operación cuando se repite miles de veces por segundo. Esa pregunta solo tiene sentido bajo carga, y por eso solo una prueba de carga puede responderla.

La contrapartida es igual de importante: una prueba de carga detecta síntomas pero no explica causas, y a veces ni siquiera detecta el síntoma que uno cree. En esta campaña, una diferencia de throughput que parecía la firma del defecto resultó ser un efecto del diseño del script. Distinguir una cosa de la otra exigió leer el script y medir desde el servidor, que es el tema del bloque de observabilidad.

## Las métricas del servidor cambiaron la lectura del defecto

Con Actuator muestreado minuto a minuto, el defecto de conexiones resultó distinto de lo que sugería la prueba de carga sola. Sin pool, la latencia del servidor no es alta desde el principio: crece de forma continua bajo carga constante, de 8 a 115 ms en el tramo sostenido del escenario `load`. Con pool, se mantiene estable entre 40 y 55 ms.

Es decir, el costo de abrir conexiones no aparece como una lentitud fija por petición sino como una degradación que se acumula con el tiempo. Una prueba corta la subestima, y un resumen agregado la esconde por completo. El escenario de resistencia, que se descartó por su duración, es justamente el que mejor la habría mostrado.

Las mismas métricas descartaron la recolección de basura como causa de los máximos aislados, y mostraron que buena parte de la latencia medida por k6 ocurre fuera de la aplicación. El detalle está en [Resultados](Resultados) y en `defectos.md`.
