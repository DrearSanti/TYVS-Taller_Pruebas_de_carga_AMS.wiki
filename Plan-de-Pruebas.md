## Alcance

El alcance es el endpoint `POST /register`, que concentra toda la lógica de negocio del servicio y es el único camino que escribe en la base de datos.

Se usaron dos scripts distintos sobre ese mismo endpoint:

| Script | Dataset | Qué valida |
| --- | --- | --- |
| register_person_k6.js | persons.csv | Status 200 y cuerpo exactamente igual a VALID |
| register_voter_k6.js | voters.csv | Que el resultado de negocio coincida con el esperado de cada fila |

Las tres corridas que forman la matriz oficial usan el script de votantes. El de personas se ejecutó una sola vez, al comienzo, y sus números se conservan como contraste en [Resultados](Resultados).

## Datos de prueba

El dataset de votantes tiene 512 filas con una columna `expected` que declara qué respuesta debe devolver el servicio para esa fila. Cubre las seis clases de equivalencia del dominio:

| Valor esperado | Filas | Qué representa |
| --- | --- | --- |
| VALID | 333 | Persona viva, mayor de edad, identificador nuevo |
| UNDERAGE | 99 | Edad entre 0 y 17, incluida la fila de edad 0 |
| DEAD | 70 | Campo alive en false |
| INVALID_AGE | 10 | Edad negativa o mayor de 120 |

Dos filas merecen mención aparte: la de edad 120 espera VALID y la de edad 121 espera INVALID_AGE. Son el borde exacto de la regla, y bajo carga verifican que la validación no se degrada cuando el sistema está ocupado.

## Parametrización y correlación

El script genera un identificador único por combinación de usuario virtual e iteración. Esto no es un adorno técnico, resuelve un problema concreto: la regla de unicidad del servicio devuelve DUPLICATED para cualquier identificador ya registrado, así que un dataset con identificadores fijos haría que todo fallara a partir de la segunda iteración.

El rango de identificadores se puede desplazar con la variable `ID_BASE` cuando no se quiere reiniciar el servicio entre corridas. Nosotros optamos por reiniciar, porque el identificador es un entero de Java y el escenario de estrés con seiscientos usuarios consume una porción considerable del rango disponible.

### Pausa entre iteraciones

Los dos scripts difieren en un parámetro que condiciona cualquier comparación entre ellos: la pausa después de cada petición, controlada por la variable `SLEEP_MS`. `register_voter_k6.js` espera 100 ms por defecto; `register_person_k6.js` no espera nada.

La pausa representa el tiempo que un usuario real tarda entre una acción y la siguiente, y fija un techo al throughput independiente de la capacidad del servicio: con 20 usuarios virtuales y 100 ms de pausa, el máximo ronda las 200 peticiones por segundo. Así, el script de personas mide cuántas peticiones atiende el servicio sin pausas, y el de votantes mide cómo responde bajo un ritmo fijado por el propio script.

La consecuencia para el análisis es directa: entre los dos scripts solo es válido comparar la latencia por petición, no el throughput. La diferencia de throughput entre ambos refleja la pausa, no el comportamiento del servicio.

## Ambiente de pruebas

El montaje separa el inyector de carga del sistema bajo prueba: el servicio corre dentro de una máquina virtual con recursos asignados, y k6 corre fuera de ella, en el sistema anfitrión. Son dos sistemas operativos distintos que comparten el mismo equipo físico, de modo que el aislamiento es de procesos y de recursos asignados, no de hardware.

| Componente | Dónde corre | Especificación |
| --- | --- | --- |
| Sistema bajo prueba | Máquina virtual VMware | Ubuntu Server 26.04.1 LTS, kernel 7.0.0-30-generic, 2 vCPU, 4 GB RAM, Java 17.0.20 JRE headless |
| Inyector de carga | Equipo anfitrión | Windows, k6, Java 17.0.18 para compilar |
| Red | VMnet1 en modo solo anfitrión | Anfitrión 192.168.242.1, máquina virtual 192.168.242.129 |

La dirección de la máquina virtual se fijó como estática en netplan en lugar de dejarla a DHCP. La razón es de reproducibilidad: un ambiente de pruebas cuya dirección cambia en cada arranque obliga a reescribir los comandos documentados, y hace que una corrida de la semana entrante no sea repetible a partir de esta wiki.

La red en modo solo anfitrión tiene la propiedad de ser independiente de la red física. Las pruebas dan el mismo resultado ejecutadas desde la universidad o desde una casa, porque VMnet1 es una red virtual que no pasa por el router del lugar.

### Por qué separar inyector y servidor

El material del curso documenta un caso donde k6 reportó un p95 de 8,3 ms mientras el servidor medía menos de 1 ms, con la CPU del portátil al 99 %. La explicación es que el proceso que genera la carga y el que la atiende competían por los mismos núcleos, de modo que el tiempo medido incluía la espera del propio inyector por CPU.

Con el servicio dentro de una máquina virtual con sus propios dos núcleos asignados, y k6 corriendo fuera, esa contaminación se reduce de forma considerable, aunque no desaparece del todo: los núcleos virtuales siguen compartiendo el procesador físico con el anfitrión. El costo de la separación es medible y lo cuantificamos: aparece en [Resultados](Resultados) como la diferencia entre el baseline ejecutado en el anfitrión y el mismo baseline contra la máquina virtual.

## Criterios de aceptación

Una corrida aprueba si cumple simultáneamente:

- Latencia p95 menor o igual a 300 ms
- Latencia p99 menor o igual a 800 ms
- Tasa de peticiones HTTP fallidas menor al 1 %
- Tasa de resultado de negocio incorrecto menor al 1 %

Estos cuatro criterios están codificados como thresholds en el script. Cuando uno se incumple, k6 termina con código de salida 99, lo que permite que el paso del pipeline falle sin necesidad de escribir lógica de comparación.

## Riesgos identificados

| Riesgo | Efecto | Mitigación aplicada |
| --- | --- | --- |
| Inyector saturado | Latencias infladas que no corresponden al servicio | Inyector y servidor en sistemas separados; la CPU física sigue compartida |
| Estado sucio entre corridas | Identificadores repetidos que devuelven DUPLICATED en masa | Reinicio del servicio antes de cada escenario |
| Dirección de red variable | Comandos documentados que dejan de funcionar | Dirección estática fijada en netplan |
| Resolución del reloj del sistema | Percentiles por debajo del milisegundo sin significado real | Declarado como limitación en el análisis |
| Errores intermitentes ignorados | Un fallo puntual que pasa desapercibido bajo el umbral del 1 % | Revisión del tipo de error, no solo de la tasa |
| Pausa del script dominando el throughput | Cifras de peticiones por segundo que no reflejan la capacidad del servicio | Análisis basado en latencia; throughput reportado como consecuencia del diseño del script |

## Lo que queda fuera de este plan

No se probaron los endpoints de Actuator bajo carga, ni el comportamiento con la base de datos poblada previamente, ni escenarios de recuperación tras caída del servicio. Tampoco se ejecutaron los escenarios de picos, resistencia y llegada constante, por las razones expuestas en [Tipos de pruebas](Tipos-de-pruebas).
