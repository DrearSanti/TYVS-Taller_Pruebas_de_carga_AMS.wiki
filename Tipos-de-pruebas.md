# Tipos de pruebas de rendimiento

Una prueba de rendimiento no es una sola cosa. Según la forma de la carga y su duración, responde preguntas distintas. Esta página describe los seis tipos y señala cuáles ejecutamos en este taller.

## Panorama general

| Tipo | Qué pregunta responde | Forma de la carga | Duración típica |
| --- | --- | --- | --- |
| Smoke de performance | ¿El entorno responde y el script funciona? | Carga mínima | 1 a 2 min |
| Baseline | ¿Cuál es el comportamiento de referencia? | VUs constantes y bajos | 5 min |
| Carga | ¿Aguanta la demanda esperada? | Rampa hasta el nivel objetivo | 14 min |
| Estrés | ¿Dónde está el punto de saturación? | Rampa más allá de lo esperado | 10 min |
| Picos | ¿Se recupera de un salto súbito? | Salto brusco y regreso | 4 min |
| Resistencia | ¿Se degrada con el tiempo? | Carga estable y prolongada | 2 h |

## Los tres que ejecutamos

La rúbrica exige un mínimo de tres escenarios implementados y versionados. Ejecutamos baseline, carga y estrés, que son los que forman una progresión coherente: uno establece la referencia, otro prueba la demanda esperada, y el tercero busca el límite.

### Baseline

Veinte usuarios virtuales constantes durante cinco minutos. No busca romper nada. Su valor está en ser el punto de comparación contra el cual se miden las demás corridas, y por eso es el escenario que más importa mantener estable entre ejecuciones: si el baseline cambia, ninguna comparación posterior significa nada.

### Carga

Rampa de cero a doscientos usuarios virtuales en dos minutos, diez minutos sosteniendo ese nivel, y dos minutos de descenso. Catorce minutos en total. Representa la demanda que el sistema debería atender en operación normal. Los dos minutos de rampa no son decorativos: subir de golpe a doscientos usuarios mediría el arranque en frío de la JVM en lugar del régimen estable.

### Estrés

Rampa de doscientos a seiscientos usuarios virtuales en cinco minutos, sosteniendo tres minutos. El objetivo no es que pase, es encontrar dónde empieza a fallar. Una corrida de estrés que sale impecable no significa que el sistema sea perfecto, significa que no se llegó lo bastante lejos.

## Los tres que no ejecutamos

### Picos

Salto de cincuenta a trescientos usuarios en un minuto y regreso. Mide elasticidad: cuánto tarda el sistema en recuperar su latencia normal después de un golpe. Lo dejamos fuera porque nuestros resultados de estrés no mostraron degradación apreciable, así que un pico de trescientos usuarios sería menos exigente que lo ya probado.

### Resistencia

Cien usuarios durante dos horas. Busca fugas de memoria y degradación por recolección de basura, problemas que solo aparecen con el tiempo. Lo descartamos por una razón práctica: dos horas de corrida en un portátil no son viables dentro del tiempo del taller, y el README advierte que un soak bloquearía cualquier revisión si se metiera al pipeline.

### Llegada constante

Cien peticiones por segundo durante cinco minutos, con modelo abierto. Es el único escenario del taller que no fija usuarios sino tasa de llegada. La diferencia se explica en [Modelos de carga](Modelos-de-carga).

## Por qué el orden importa

Los escenarios se ejecutaron en este orden: baseline, carga, estrés. Correr el estrés primero habría dejado la base de datos con millones de registros, y el baseline posterior habría medido un sistema con una tabla enorme en lugar de una limpia.

Por la misma razón, el servicio se reinicia entre corridas. La base H2 vive en memoria mientras viva el proceso de Java, así que reiniciar es la única forma de garantizar que cada escenario arranca del mismo estado. Sin ese reinicio, los identificadores que genera el script chocan con los de la corrida anterior y todo lo que esperaba VALID devuelve DUPLICATED, lo que dispara la métrica de resultado incorrecto sin que el servicio tenga ningún problema.
