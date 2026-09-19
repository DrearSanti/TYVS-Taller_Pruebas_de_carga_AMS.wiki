# Taller de Pruebas de Carga y Rendimiento

Wiki del taller de Testing y Validación de Software sobre el caso Registraduría.

Repositorio: https://github.com/DrearSanti/TYVS-Taller_Pruebas_de_carga_AMS

## Equipo

| Integrante | Bloque | Criterios de la rúbrica que cubre |
| --- | --- | --- |
| Santiago Escobar | A. Ejecución, matriz y análisis | Ejecución y artefactos, Matriz de rendimiento, Análisis de resultados |
| Antonio Benítez | B. Observabilidad y defectos | Observabilidad del servidor, Gestión de defectos |
| Mateo Ramírez | C. CI, estructura y plan | CI/CD y gates, Estructura del repositorio, Plan de pruebas |

La reflexión técnica la escriben los tres, cada uno sobre su bloque.

## Dominio del sistema

El sistema bajo prueba es un servicio de registro de ciudadanos construido con Spring Boot 2.7.18 sobre Tomcat 9.0.83 y una base de datos H2 en memoria. Expone un único endpoint de negocio:

`POST /register` recibe un JSON con nombre, identificador, edad, género y estado de vida, y devuelve siempre HTTP 200 con un cuerpo de texto que indica el resultado de negocio.

El detalle que define todo el diseño de las pruebas es que el código HTTP no distingue el resultado. Las cinco respuestas posibles viajan con el mismo 200 OK:

| Cuerpo | Significado |
| --- | --- |
| VALID | Persona viva, mayor de edad, identificador nuevo. Único registro exitoso. |
| UNDERAGE | Edad entre 0 y 17 años. |
| DEAD | El campo alive viene en false. |
| INVALID_AGE | Edad negativa o mayor de 120. |
| DUPLICATED | El identificador ya existe en la base. |

Una prueba que solo verifique el status 200 daría por bueno un servicio que rechaza a todo el mundo. Por eso la validación de las corridas se hace contra el resultado de negocio esperado, fila por fila del dataset, y no contra el código HTTP.

## Objetivos de rendimiento

| Métrica | Objetivo |
| --- | --- |
| Latencia p95 | menor o igual a 300 ms |
| Latencia p99 | menor o igual a 800 ms |
| Tasa de error HTTP | menor al 1 % |
| Tasa de resultado de negocio incorrecto | menor al 1 % |
| Throughput de referencia | mayor o igual a 100 req/s |

Estos umbrales están escritos como thresholds dentro de los scripts de k6, de modo que una corrida que los incumpla termina con código de salida distinto de cero. Eso permite usarlos como gate del pipeline sin lógica adicional.

## Índice de la wiki

1. [Tipos de pruebas](Tipos-de-pruebas)
2. [Modelos de carga](Modelos-de-carga)
3. [Plan de pruebas](Plan-de-pruebas)
4. [Ejecución](Ejecucion)
5. [Resultados](Resultados)
6. [Conclusiones técnicas](Conclusiones-tecnicas)
7. [Mejoras propuestas](Mejoras-propuestas)
8. [Reflexión final](Reflexion-final)
