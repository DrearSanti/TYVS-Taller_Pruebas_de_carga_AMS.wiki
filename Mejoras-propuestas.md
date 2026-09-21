Las acciones se ordenan por la relación entre el valor que aportan y el esfuerzo que exigen.

## Al código del servicio

### Incorporar un pool de conexiones

El método `registerVoter` realiza dos operaciones de base de datos por petición, y el repositorio abre una conexión nueva en cada una mediante `DriverManager.getConnection`. Con seiscientos usuarios virtuales eso significa miles de conexiones creadas y destruidas por segundo.

HikariCP viene incluido con Spring Boot, de modo que la corrección consiste en configurar el origen de datos para que lo use en lugar de abrir conexiones directamente. Es un cambio acotado. Su justificación viene de la lectura del código y de las métricas del servidor, no de la comparación entre los dos scripts, que resultó estar dominada por la pausa entre iteraciones.

La corrección se aplicó en la rama `feature/observabilidad`. Eliminó la degradación progresiva de la latencia del servidor, pero no aumentó el throughput medido por k6; el análisis está en [Resultados](Resultados), sección de correlación con métricas del servidor.

### Revisar el comportamiento en arranque en frío

El único error de las corridas de la matriz fue un timeout ocurrido a los dos segundos de iniciar la corrida de estrés, cuando la carga estaba en su nivel más bajo del escenario. Apunta a que el proceso es vulnerable mientras la máquina virtual de Java calienta.

Dos caminos posibles: incorporar un calentamiento explícito que ejercite las rutas principales antes de aceptar tráfico, o retrasar la señal de disponibilidad del servicio hasta que esté en régimen. El segundo encaja mejor con un despliegue orquestado, donde la sonda de disponibilidad decide cuándo enviar tráfico.

## Al diseño de las pruebas

### Repetir los escenarios sin pausa entre iteraciones

El script de votantes pausa 100 ms por iteración, lo que fija el throughput de cada escenario y limita la presión real sobre el servicio. Ejecutar los escenarios con `SLEEP_MS` en cero permitiría medir la capacidad efectiva del servicio y, con alta probabilidad, encontrar el punto de saturación que el escenario de estrés no alcanzó.

No requiere modificar el script, basta con agregar `--env SLEEP_MS=0` al comando de k6. La pausa tiene sentido para simular el tiempo de reflexión de un usuario real; para una prueba de capacidad, conviene eliminarla o declararla explícitamente en el análisis.

### Ejecutar el escenario de llegada constante

Los tres escenarios ejecutados usan modelo cerrado, que subestima la degradación porque la carga se autorregula cuando el sistema se pone lento. El script de votantes incluye un escenario de cien peticiones por segundo con modelo abierto que permitiría ver el comportamiento real de las colas.

Es una de las mejoras de mayor valor para el análisis, porque pone en duda o confirma la conclusión principal de esta campaña. Cuesta cinco minutos de ejecución.

### Llegar hasta la saturación

El escenario de estrés terminó con el p95 en el 14 % del presupuesto de latencia, sin encontrar el punto de quiebre. Un escenario que suba más allá de seiscientos usuarios virtuales, o que corra contra una máquina virtual con un solo núcleo asignado, encontraría el límite que esta campaña no alcanzó.

Reducir los recursos de la máquina virtual es la vía más económica: no requiere más tiempo de ejecución y acerca el punto de saturación al rango que ya sabemos medir.

Antes de reducir recursos, conviene eliminar la pausa del script, que es la causa más probable de que el estrés no haya saturado el servicio.

### Agregar el percentil 99 al resumen

Los scripts declaran un threshold de p99 menor a 800 ms y lo reportan cumplido, pero la configuración de `summaryTrendStats` no incluye ese percentil, de modo que el valor numérico no queda registrado en los artefactos.

Agregar `p(99)` a esa lista es un cambio de una línea que completa la evidencia. Exige volver a ejecutar los escenarios para que los resúmenes lo contengan.

### Medir con un reloj de mayor resolución

Los valores de p95 de 2 ms y 4 ms están cerca del piso de resolución del reloj del sistema en Windows, lo que se evidencia en los mínimos reportados como 0 ms. Ejecutar el inyector desde un sistema con temporizadores de mayor precisión daría cifras defendibles en ese rango.

Es una mejora menor mientras las mediciones relevantes estén por encima de los diez milisegundos.

## Al ambiente de pruebas

### Poblar la base antes de medir

Todas las corridas arrancan contra una base H2 vacía y la van llenando. Eso significa que la primera petición de cada escenario consulta una tabla sin filas y la última consulta una tabla con millones.

Un ambiente más representativo partiría de un volumen de datos fijo y conocido, de modo que el costo de las consultas no varíe a lo largo de la corrida.

### Automatizar el ciclo de reinicio y ejecución

El procedimiento actual exige interrumpir el proceso de Java, relanzarlo, esperar el arranque y lanzar k6 a mano. Un guion que encadene esos pasos y espere a `/actuator/health` con un bucle eliminaría el riesgo de ejecutar un escenario contra un servicio que todavía no terminó de arrancar, o contra una base sucia de la corrida anterior.

El flujo de integración continua que trae el repositorio ya resuelve esto del lado del pipeline; falta el equivalente para la ejecución local.

### Separar físicamente el inyector

La máquina virtual y k6 comparten el procesador del anfitrión, de modo que la separación es lógica y no física. Con la VM saturando sus dos núcleos, el anfitrión le resta tiempo a ambos procesos, y la latencia medida por k6 incluye esa espera (defecto PERF-04). Ejecutar k6 desde una segunda máquina física eliminaría esa fuente de ruido.
