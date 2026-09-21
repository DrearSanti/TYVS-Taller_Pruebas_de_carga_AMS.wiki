## Preparación del ambiente

Los pasos siguientes reproducen el montaje descrito en [Plan de pruebas](Plan-de-pruebas), partiendo de una instalación limpia.

### Máquina virtual

1. Crear la máquina en VMware con 2 vCPU, 4 GB de RAM y disco de 20 GB en un solo archivo.
2. Asignar el adaptador de red en modo solo anfitrión (VMnet1).
3. Instalar Ubuntu Server marcando la opción de servidor OpenSSH durante el asistente.

Si VMware advierte que el adaptador solo anfitrión no está disponible, el servicio correspondiente no arrancó en el anfitrión. Se resuelve abriendo el Editor de red virtual como administrador y restaurando los valores predeterminados, lo que recrea los adaptadores VMnet1 y VMnet8.

### Instalación de dependencias en la máquina virtual

La red en modo solo anfitrión no tiene salida a internet, así que la instalación de paquetes requiere cambiar temporalmente el adaptador a NAT, instalar, y devolverlo a solo anfitrión.

```
sudo apt update
sudo apt install -y openjdk-17-jre-headless curl jq
```

Se instala el entorno de ejecución y no el kit de desarrollo porque la compilación ocurre en el anfitrión. La variante headless omite las bibliotecas gráficas, que en un servidor sin pantalla no cumplen ninguna función.

### Dirección estática

Contenido de `/etc/netplan/50-cloud-init.yaml`:

```yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: false
      addresses:
        - 192.168.242.129/24
```

No se declara puerta de enlace ni DNS de forma deliberada: en modo solo anfitrión no existe salida a internet, y declarar una puerta de enlace inexistente retrasa el arranque del sistema.

```
sudo chmod 600 /etc/netplan/50-cloud-init.yaml
sudo netplan apply
```

La confirmación de que la dirección quedó fija es que `ip addr show ens33` reporte `valid_lft forever` en lugar de un tiempo de arrendamiento en segundos.

### Instalación de k6 en el anfitrión

```
winget install k6 --source winget
```

Debe abrirse una terminal nueva antes de verificar con `k6 version`, porque las terminales ya abiertas conservan la variable PATH que tenían al iniciarse.

## Ciclo de ejecución de un escenario

Cada corrida sigue siempre la misma secuencia. Los comandos de Maven se ejecutan dentro de `registraduria/`, los de k6 desde la raíz del repositorio.

### 1. Compilar en el anfitrión

```
cd registraduria
mvn -DskipTests clean package
```

### 2. Transferir el artefacto a la máquina virtual

```
scp target\registraduria-1.0-SNAPSHOT.jar santi@192.168.242.129:~/
```

Este paso solo es necesario cuando el código cambió. Para repetir un escenario sobre el mismo build, basta con reiniciar el servicio.

### 3. Levantar el servicio dentro de la máquina virtual

Por SSH desde el anfitrión:

```
ssh santi@192.168.242.129
java -jar registraduria-1.0-SNAPSHOT.jar
```

El servicio queda en primer plano ocupando esa sesión. El arranque toma alrededor de cuatro segundos y termina con la línea que reporta `Started RegistryApplication`.

### 4. Verificar desde el anfitrión

```
curl.exe http://192.168.242.129:8080/actuator/health
```

Esta verificación es la que importa, y no la equivalente hecha desde dentro de la máquina virtual. Confirma que el servicio es alcanzable a través de VMnet1, que es el camino que van a recorrer las peticiones de k6.

### 5. Ejecutar el escenario

Desde la raíz del repositorio, en el anfitrión:

```
k6 run --env BASE_URL=http://192.168.242.129:8080 --env SCENARIO=baseline perf/scripts/register_voter_k6.js
k6 run --env BASE_URL=http://192.168.242.129:8080 --env SCENARIO=load perf/scripts/register_voter_k6.js
k6 run --env BASE_URL=http://192.168.242.129:8080 --env SCENARIO=stress perf/scripts/register_voter_k6.js
```

La configuración se pasa con `--env` y no con variables de entorno del sistema. En la línea de comandos de Windows, `set BASE_URL="http://..."` almacena las comillas dentro del valor y produce una URL inválida.

### 6. Reiniciar el servicio antes del siguiente escenario

Interrumpir el proceso de Java con Control+C y volver a lanzarlo. La base H2 reside en memoria dentro del proceso, de modo que reiniciar es lo que garantiza que cada escenario arranque contra una base vacía.

## Terminales involucradas

Durante una corrida hay dos terminales activas y cada una tiene un rol fijo.

| Terminal | Identificada por el prompt | Qué se ejecuta ahí |
| --- | --- | --- |
| Sesión SSH | `santi@registraduria-local:~$` | El servicio Java, consultas a Actuator dentro de la máquina virtual |
| PowerShell del anfitrión | `PS C:\Users\...` | k6, git, verificaciones con curl |

Ejecutar k6 dentro de la sesión SSH anularía la separación entre inyector y servidor, que es el motivo por el que se montó la máquina virtual.

## Artefactos generados

Cada corrida escribe dos archivos en `perf/results/` a través de la función `handleSummary` del script:

| Archivo | Contenido |
| --- | --- |
| summary-voters-{escenario}.json | Resumen completo con todas las métricas y el estado de los thresholds |
| {escenario}.json | Copia con el nombre que pide la rúbrica |

Ambos los escribe el script automáticamente, no hace falta copiarlos a mano.

La carpeta `perf/results/` está excluida por el archivo `.gitignore` del repositorio original, con la intención de evitar que se versionen los volcados de la opción `-o json=`, que superan los doscientos megabytes por corrida. Como la rúbrica exige entregar los resúmenes, se agregaron excepciones explícitas:

```
perf/results/*
!perf/results/.gitkeep
!perf/results/summary-*.json
!perf/results/baseline.json
!perf/results/load.json
!perf/results/stress.json
```

Las líneas con signo de admiración deben ir después de la regla que ignora la carpeta; en orden inverso no tienen efecto.

## Captura de métricas del servidor

Por defecto, Spring Boot 2.7 expone por HTTP solo `/actuator/health`. Para las corridas con observabilidad el servicio se lanza con dos argumentos adicionales, sin modificar código:

```
java -jar registraduria-1.0-SNAPSHOT.jar --management.endpoints.web.exposure.include=health,metrics --server.tomcat.mbeanregistry.enabled=true
```

El primero expone `/actuator/metrics`; el segundo activa las métricas de hilos de Tomcat, que vienen desactivadas. Ambas corridas de una comparación deben lanzarse con exactamente los mismos argumentos.

En una PowerShell del anfitrión, desde la raíz del repositorio, se inicia la captura justo antes de lanzar k6:

```
powershell -ExecutionPolicy Bypass -File perf\scripts\capturar_actuator.ps1 -Fase antes
```

El script consulta Actuator una vez por minuto durante quince minutos y guarda cada respuesta en `perf/results/actuator-{fase}/`. Al terminar, las muestras se resumen por minuto con:

```
powershell -ExecutionPolicy Bypass -File perf\scripts\resumen_actuator.ps1
```

`handleSummary` sobrescribe `perf/results/load.json` y `summary-voters-load.json`, que son los resultados versionados de la matriz. Después de cada corrida propia hay que renombrar esos dos archivos y restaurar los originales con `git restore perf/results/`.

## Pipeline de integración continua

El flujo vive en `.github/workflows/perf.yml`. La plantilla original quedó versionada en `perf/ci/github-actions.yml`, pero GitHub Actions solo lee los workflows de `.github/workflows/`, así que desde esa ubicación no se ejecuta.

### Qué hace el flujo

Seis pasos, en orden: compila el servicio con Maven, lo levanta en segundo plano dentro del propio runner, instala k6 en una versión fija, prepara la carpeta de resultados, ejecuta el escenario y publica los resúmenes como artefacto.

El paso de levantar el servicio es el que decide si todo lo demás sirve. Es el error más común al llevar pruebas de rendimiento a integración continua: se configura k6 correctamente y se apunta a un servicio que nadie arrancó. El flujo lanza el jar en segundo plano y espera a `/actuator/health` con un bucle de hasta sesenta reintentos de dos segundos.

Ese bucle no es reemplazable por una espera fija. Un `sleep 30` a veces alcanza y a veces no, según la carga del runner en ese momento, y produce fallos que no corresponden a ningún defecto del sistema.

### Los gates

No hay lógica de evaluación en el workflow. Los `thresholds` declarados en el script son el criterio: si el p95 supera el SLO o alguna de las tasas de error pasa del 1 %, k6 termina con código distinto de cero y el paso falla solo. Escribir comparaciones o parsear el JSON sería duplicar una decisión que ya está tomada en el script.

Se ejecuta únicamente `register_voter_k6.js`, y es deliberado. Ese script valida latencia y resultado de negocio; `register_person_k6.js` solo verifica que el cuerpo diga VALID. El gate del primero es estrictamente más fuerte, así que correr ambos alargaría el pipeline sin agregar cobertura.

### Qué corre en cada disparador

| Disparador | Escenario | Motivo |
| --- | --- | --- |
| Pull request a master | baseline, 5 min | Tiempo tolerable para una revisión |
| Programado, 06:00 UTC | load, 14 min | Cobertura de carga nominal sin bloquear a nadie |
| Manual | el que se elija | Estrés, pico y resistencia bajo demanda |

La rúbrica pide ejecutar baseline y carga en cada pull request. Carga dura catorce minutos y estrés diez; sumados al empaquetado bloquearían cada revisión más de media hora, y un gate que estorba termina esquivado. Se optó por baseline en cada pull request y carga en ejecución nocturna, con todos los escenarios disponibles bajo demanda. La cobertura en el tiempo es la misma; lo que cambia es cuándo se paga.

Los cinco minutos del baseline son un piso, no una elección. El escenario está definido como `constant-vus` de 20 usuarios durante `5m` dentro del script, y esa definición manda sobre la línea de comandos.

### Sobre los umbrales

Los gates quedaron en los valores del SLO: p95 menor a 300 ms, p99 menor a 800 ms, error HTTP menor al 1 % y resultado de negocio incorrecto menor al 1 %. Las mediciones reales quedaron muy por debajo, y la tentación de ajustar el umbral a lo medido es entendible: un gate que permite setenta veces el valor observado no va a avisar de una degradación gradual.

No se hizo, por una razón concreta: no conocemos la varianza del entorno donde corre el pipeline. Tenemos una sola muestra del runner. Un umbral ajustado a la medición puede pasar hoy y fallar la semana entrante sin que nadie haya tocado el código, y no tenemos datos para anticiparlo. El umbral representa el acuerdo de servicio, no la mejor marca, y su trabajo es avisar cuando el sistema deja de cumplir lo prometido.

Si se quisiera detección de regresiones además del gate de SLO, la forma correcta sería comparar el resumen de cada corrida contra el baseline versionado y reportar la variación porcentual como información, sin hacer fallar la construcción.

### Artefactos publicados

Cada corrida publica un artefacto `perf-results-<escenario>-<número>` con los `summary-*.json` generados por `handleSummary`, descargable desde la página de la ejecución en Actions.

No se publica el volcado de `-o json=`, que registra cada punto de dato individual y supera los doscientos megabytes por corrida. La carpeta `perf/results/` está excluida del repositorio salvo excepciones explícitas, pero eso no afecta a los artefactos del pipeline, que se publican por un canal distinto.

### Evidencia de ejecución
<img width="1286" height="406" alt="Screenshot 2026-09-20 at 7 58 23 PM" src="https://github.com/user-attachments/assets/74b752da-b5a4-40b9-b5c6-2268fe3a00e8" />
<img width="1283" height="602" alt="Screenshot 2026-09-20 at 7 58 36 PM" src="https://github.com/user-attachments/assets/25293128-1eeb-43da-9c36-5752bca25eac" />


Corrida sobre el pull request que introdujo el propio workflow. Estado correcto, cinco minutos y cuarenta y cuatro segundos de duración total, y un artefacto publicado: `perf-results-baseline-1`, de 5,19 KB, con el resumen de la corrida.

Las dos advertencias y el aviso que aparecen en la sección de anotaciones no corresponden a fallos de la ejecución: señalan que `actions/setup-java@v4` quedará obsoleto y que la etiqueta `ubuntu-latest` cambiará de versión de Ubuntu en octubre de 2026. Ninguno afecta el resultado del gate. Se dejan registrados porque son deuda de mantenimiento del flujo, no de las pruebas.

<img width="691" height="172" alt="Screenshot 2026-09-20 at 7 53 36 PM" src="https://github.com/user-attachments/assets/33959c54-6b28-4b48-a4e2-bfb31e6c2e7c" />

Resumen que imprime la función `handleSummary` al cerrar el escenario: 58 948 peticiones completadas, cero iteraciones interrumpidas, p95 de 2 ms y cero resultados de negocio incorrectos. El valor del p95 viene redondeado por la función; la cifra con decimales está en el artefacto.



<img width="2000" height="532" alt="image" src="https://github.com/user-attachments/assets/1a82a35b-aa87-4ce0-bcb5-83ffbe4fe2d7" />
<img width="2000" height="779" alt="image" src="https://github.com/user-attachments/assets/a54b0b5a-cfe3-4f68-a5d7-f84adb98350b" />
Corrida sobre el pull request de observabilidad, que introdujo el pool de conexiones con HikariCP y modificó `pom.xml`, `RegistryConfig.java` y `RegistryRepository.java`. Es la primera ejecución del gate sobre un cambio del código del servicio: las tres anteriores solo tocaron el workflow y la documentación, de modo que no podían degradar nada. Esta sí podía. El gate compiló el servicio con el cambio, lo levantó, ejecutó el escenario baseline y lo aprobó dentro del SLO en cinco minutos y cuarenta y un segundos.

### Un resultado que confirma una conclusión anterior

El p95 medido en el runner de GitHub coincide con el del anfitrión por loopback, y ambos quedan por debajo del medido contra la máquina virtual.

| Ambiente | Peticiones | p95 |
| --- | --- | --- |
| Anfitrión, loopback | 58 920 | 2 ms |
| Máquina virtual vía VMnet1 | 58 357 | 4 ms |
| Runner de GitHub, localhost | 58 948 | 2 ms |

La sección de [Resultados](Resultados) concluye que los dos milisegundos adicionales de la máquina virtual son el peaje fijo de atravesar VMnet1, y no una limitación de capacidad. El runner lo confirma desde una tercera máquina que el equipo no configuró ni controla: sin salto de red, el mismo número que el loopback.

El conteo de peticiones también coincide en los tres ambientes, y por una razón que conviene explicitar: el script pausa cien milisegundos por iteración, de modo que veinte usuarios virtuales tienen un techo de doscientas peticiones por segundo por construcción. El escenario baseline mide latencia, no capacidad.
