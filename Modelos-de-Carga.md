Cómo se genera la carga determina qué mide la prueba. Esta página explica las dos formas de modelarla y por qué la diferencia importa más de lo que parece.

## Usuarios virtuales frente a peticiones por segundo

Un usuario virtual es un hilo que ejecuta el script en bucle: envía una petición, espera la respuesta, y vuelve a empezar. Las peticiones por segundo son otra cosa: una tasa de llegada que no espera a nadie.

| Dimensión | Usuarios virtuales | Peticiones por segundo |
| --- | --- | --- |
| Qué fija el ingeniero | Cuántos clientes simultáneos hay | Cuántas peticiones llegan por segundo |
| Qué resulta de la prueba | El throughput | La cola de espera |
| A qué se parece | Un call center con N agentes | Un sistema de tiquetes de soporte |

## Modelo cerrado y modelo abierto

En el modelo cerrado se fija el número de usuarios simultáneos. Cada uno envía su siguiente petición solo cuando recibe la respuesta anterior. Esto tiene una consecuencia poco intuitiva: si el sistema se degrada y tarda más en responder, los usuarios virtuales también esperan más, y terminan enviando menos carga. Es decir, el modelo cerrado alivia la presión justo en el momento en que debería aumentarla.

En el modelo abierto se fija la tasa de llegada. Las peticiones entran al ritmo definido sin importar si el sistema las está atendiendo o no. Si el sistema se atora, la cola crece. Eso es lo que hace el tráfico real: los usuarios de una aplicación no esperan cortésmente a que el servidor se desocupe antes de hacer clic.

## Qué usamos y por qué

Los tres escenarios que ejecutamos son cerrados, con usuarios virtuales. La razón es que los escenarios baseline, load y stress del script están definidos así, y son los que pide la rúbrica.

Esto es una limitación consciente de nuestras mediciones y conviene declararla: un modelo cerrado subestima la degradación. Los números de latencia que reportamos en [Resultados](Resultados) describen el comportamiento del sistema cuando la carga se autorregula, no cuando se le acumula.

El script de votantes incluye un escenario de llegada constante a cien peticiones por segundo que permitiría comparar ambos modelos sobre el mismo servicio. No lo ejecutamos por tiempo, y queda registrado en [Mejoras propuestas](Mejoras-propuestas) como el siguiente paso natural.

## Rampa y calentamiento

Los escenarios de carga y estrés no arrancan de golpe en su nivel objetivo, sino que suben progresivamente. Dos razones lo justifican.

La primera es la máquina virtual de Java. Al arrancar, el código se interpreta; solo después de ejecutarse muchas veces el compilador JIT lo traduce a código nativo optimizado. Una prueba que mida los primeros segundos está midiendo el intérprete, no el servicio en régimen.

La segunda es que una rampa permite ver en qué punto de la subida aparece la degradación. Si la latencia se dispara al llegar a cierto número de usuarios, la rampa lo muestra; un salto instantáneo solo mostraría el resultado final.

En nuestra corrida de estrés esto se hizo visible de una manera concreta: el único error de toda la campaña ocurrió a los dos segundos de arrancar, durante la subida desde doscientos usuarios, y no en el pico de seiscientos. El detalle está analizado en [Resultados](Resultados).
