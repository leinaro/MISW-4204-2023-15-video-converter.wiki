# Resultados de la ejecución de las pruebas

Este documento fué construido a partir de la sesión registrada en el siguiente video:

- [Entrega 5 - Video sustentación semana 7 - 8](https://uniandes-my.sharepoint.com/:v:/g/personal/ia_rojas2_uniandes_edu_co/EUMJSXXfkKhNgBUYHP4FNagBrCO37-MP07Izo2eCKmx9cg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=t6tmP3)

- ## Configuracion de cloud run para API
![Captura de pantalla 2023-12-03 095753](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/c45d7b9b-1892-4a15-bd99-0cb9a4269ff3)

- ## Configuracion de cloud run para Worker
![Captura de pantalla 2023-12-03 095852](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/6cd43f74-3cce-4aec-b5ed-b6ab44092ab2)

Despues de configurar el API y el Worker en cloudrun procedemos a ejecutar las pruebas, encontramos y resolvimos algunos issues con el worker, y tuvimos que ejecutar las pruebas nuevamente, esta vez configuramos 3 instancias para cada servicio de cloudrun.

Altualmente enviamos diferentes configuraciones de usuarios concurrentes y tipos de peticiones con los siguientes resultados.

Se comprobó que se estaban creando las 3 instancias del worker

### Prueba 1 usuario 5 peticiones 
|usuarios concurrentes | requests| tipo request |capa web|capa batch|tiempo convertir archivo|estado del sistema |
|-|-|--|--|-|-|--|
|1 usuario |5 iteraciones | login + video Upload|normal, promedio de 350 ms|normal | promedio 11.5 Seg|normal|
|2 usuarios |5 iteraciones | login + video Upload|normal, promedio de 313 ms|normal | promedio de 34.5 seg|normal|
|2 usuarios |10 iteraciones | login + video Upload|normal, promedio de 373 ms|normal | promedio de 23.5 seg|normal|
|3 usuarios |20 iteraciones | login + video Upload|normal, promedio de 367 ms|normal | promedio de 11.5 seg|normal|
|7 usuarios |100 iteraciones | login + video Upload|normal, promedio de 599 ms|normal| promedio de 14.45 seg|normal|

Como se muestra en la tabla, la capa batch se tiene unos picos de procesamiento mientras sube una instancia nueva pero despues de tener la instancia corriendo el tiempo de procesamiento vuelve al promedio de 14 segundos.

vemos en el log de K6 que todas las peticiones se enviaron a la capa web de manera satisfactoria.

![Captura de pantalla 2023-12-03 104219](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/5951dab4-e76a-4888-adec-f2c78c9ccbb3)


En la base de datos vemos que ninguna de las peticiones pasó el umbral de los 60 segundos.
![Captura de pantalla 2023-12-03 104435](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/bf599db1-ff6c-498a-bcd8-a1ef85aa3c59)


gráfico del comportamiento de cloudrun para el worker
![Captura de pantalla 2023-12-03 104351](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/c1b119fa-1259-40d7-bf80-5e644280a2bc)

gráfico del comportamiento de pubsub
![Captura de pantalla 2023-12-03 104406](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/58bba23e-0ed1-49da-a82c-1a9ecccf6fd2)

A continuación daremos respuesta a algunas de las preguntas planteadas en el plan de pruebas 

### 1) Determinar el usuarios concurrentes que puede manejar la capa BATCH del sistema sin degrarse.

pudimos comprobar que el sistema soporta al menos 7 usuarios concurrentes enviando un total de 100 peticiones de convertir formato de video de 7 MB en condiciones normales de operación.

y se puede incrementar a una siguiente etapa para la que se necesitarían más créditos de GCP.

### 2) Determinar el promedio de tiempo de respuesta del componente API al subir archivos cuando sistema esta en operación normal en diferentes infraestructuras.

En promedio los tiempos de respuesta del componente API (capa web) es de **450.75 ms** hasta 3 usuarios con 20 iteraciones
y **599 ms** para 7 usuarios concurrentes con 100 iteraciones.

### SLI
indicador de nivel de servicio (SLI)

web: latencia, tiempo de respuesta de cada request menor a 600ms
Batch: latencia, tiempo para convertir archivos menor a 60 segundos

### SLO
objetivo de nivel de servicio (SLO)

web: 98% de las peticiones debe responder en menos de 500 ms.

Batch: 90% de las tareas de conversion de archivos se realizan en menos de 60 segundos

### SLA
acuerdo de nivel de servicio (SLA)

Consideramos que con la configuracion actual (autoescalamiento de API y Batch de 1 a 3 instancias) usando **Cloud Run** podemos garantizar que el 90 % de las peticiones se completarán en un tiempo menor a 60 segundos.
