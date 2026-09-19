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

## Pipeline de integración continua

Pendiente. Esta sección la completa Mateo con el detalle del flujo de GitHub Actions, la configuración de los gates y los artefactos publicados.
