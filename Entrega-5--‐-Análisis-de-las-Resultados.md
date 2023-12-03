# Resultados de la ejecución de las pruebas

Este documento fué construido a partir de la sesión registrada en el siguiente video:

- [Entrega 5 - Video sustentación semana 7 - 8](https://uniandes-my.sharepoint.com/:v:/g/personal/ia_rojas2_uniandes_edu_co/EUMJSXXfkKhNgBUYHP4FNagBrCO37-MP07Izo2eCKmx9cg?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=t6tmP3)


Se realizaron diferentes ejecuciones de las pruebas,  la primera para determinar si realmente se estaban creando nuevas instancias de ComputeEngine
en el grupo de isntancias par el worker, se modificó el ajuste de escala automático para que autoescalara cuando se supera el 70% de Uso de CPU luego ejecutamos las pruebas de carga utilizando la herramienta K6 desde el servidor en aws.

![image](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/43faf282-dc8a-4222-8d30-7c5bed738ef5)


Altualmente enviamos diferentes configuraciones de usuarios concurrentes y tipos de peticiones con los siguientes resultados.

### Prueba de autoescalamiento 

Se comprobó que se estaban creando las 3 instancias del worker cuando se superaba el 70% de uso de CPU

### Prueba autoescalamiento capa Batch Rango de 70% de uso de CPU  par los dos grupos de instancias.
|usuarios concurrentes | requests| typo request |capa web|capa batch|Ajuste de escala Uso de CPU|estado del sistema |
|-|-|--|--|-|-|--|
|1 usuario |10 iteraciones | login + video Upload|normal, latencia < 350 ms|normal - creando instancias|70%|normal - 1 activa 2 instacias en escalamiento|
|1 usuario |10 iteraciones | login + video Upload|normal, latencia < 350 ms|normal 3 instancias|70%|normal - 3 instacias|

Como se muestra en la tabla, la capa batch se degrada muy rápido ya que las tareas relacionadas a la conversion de video utilizan altos recursos de CPU, 
desde la primera ejecución de las pruebas se escaló el grupo de instancias del worker.

El siguiente gráfico muestra el tiempo de conversión en las primeras 2 iteraciones, la primera hasta el archivo 10 en donde solo había 1 instancia y luego se crearon 2 instancias más debido a la configuración de escalamiento.

la segunda parte (archivos 11 al 20) se muestra que el rendimiento mejoró y el tiempo que se usó para coinvertir el formato disminuyó, esto debido a que las 3 instancias del worker ya se habían creado.

![image](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/7e07c886-687b-402b-8fcb-32ec8ba6bda3)

procedimos a aumentar la cantidad de usuarios concurrentes y se obtuvieron los siguientes resultados.

|usuarios concurrentes | requests| typo request |capa web|capa batch|Ajuste de escala Uso de CPU|estado del sistema |
|-|-|--|--|-|-|--|
|2 usuarios |10 iteraciones | login + video Upload|normal, latencia < 485.19 ms|degradado 3 instancias|70%|normal - 3 instacias|

vemos en el log de K6 que todas las peticiones se enviaron a la capa web de manera satisfactoria.
![image](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/af6db05b-9a8d-4aea-856c-427298fe425d)

En la base de datos vemos que la capa batch se encuentra degradada ya que el procesamiento de los primeros archivos toma alrededor de 20 segundos pero luego se ven tiempos de 77, 91 y 230 segundos.
![image](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/cb5c7c30-dbd4-4bf1-aede-e35c564a06c1)

podemos concluir que la cantidad de archivos procesados aumentó en comparacion con el ejercicio de la 
[entrega 2](https://github.com/leinaro/MISW-4204-2023-15-video-converter/wiki/Entrega-2--An%C3%A1lisis-de-resultados-GCP-nube-p%C3%BAblica-(Semana-3)#6-determinar-la-cantidad-de-usuarios-concurrentes-que-puede-manejar-el-sistema-sin-degrarse-en-diferentes-infraestructuras) 
ya que con 2 usuarios concurrentes y 3 iteraciones el sistema estaba completamente degradado y los tiempos de respuesta aumentaban de manera considerable.
al tener un grupo de instancias se pudo lñlegar a tener 2 usuarios concurrentes con 10 iteraciones, si se modificara el tipo de máquina usada en el grupo de instancia del worker y se aumentara el limite máximo de instancias seguramente obtendríamos mejores resultados.


A continuación daremos respuesta a algunas de las preguntas planteadas en el plan de pruebas 

### 1) Determinar el usuarios concurrentes que puede manejar la capa BATCH del sistema sin degrarse.

pudimos comprobar que el sistema soporta al menos 2 usuarios concurrentes enviando un total de 10 peticiones de convertir formato de video de 7 MB en condiciones normales de operación.

### 2) Determinar el promedio de tiempo de respuesta del componente API al subir archivos cuando sistema esta en operación normal en diferentes infraestructuras.

En promedio los tiempos de respuesta del componente API (capa web) es de **485ms**

### SLI
indicador de nivel de servicio (SLI)

web: latencia, tiempo de respuesta de cada request menor a 500ms

Batch: latencia, tiempo para convertir archivos menor a 60 segundos

### SLO
objetivo de nivel de servicio (SLO)

web: 98% de las peticiones debe responder en menos de 500 ms.

Batch: 63 % de las tareas de conversion de archivos se realizan en menos de 60 segundos

Batch: 76 % de las tareas de conversion de archivos se realizan en menos de 90 segundos

### SLA
acuerdo de nivel de servicio (SLA)

Consideramos que con la configuracion actual (autoescalamiento de la capa batch de 1 a 3 instancias de compute Engine) podemos garantizar que el 53 % de las peticiones se completarán en un tiempo menor a 60 segundos.
y que el 66% de las peticiones se completarán en menos de 90 segundos.
