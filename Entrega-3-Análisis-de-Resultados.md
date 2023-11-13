# Resultados de la ejecución de las pruebas

Este documento fué construido a partir de la sesión registrada en el siguiente video:

- [Entrega 2 - Video sustentación](https://uniandes-my.sharepoint.com/:v:/g/personal/ia_rojas2_uniandes_edu_co/EavcyEaHReRGk0CysnkfjsoBuKqmS3_P0xRJHsHKKkeWQw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=BHUMIP)
- [Anexo, reportes generados](https://uniandes-my.sharepoint.com/:f:/g/personal/jd_rios2_uniandes_edu_co/Eo9bqhi2yTZHiUmGx3XKD-wBeQfuveSOr65XWhfNpB5WTA?e=QJEsAP)


Después de tener configuradas las máquinas virtuales de Compute engine (GCP) y Amazon EC2 procedimos a ejecutar las pruebas de carga utilizando la herramienta K6 desde el servidor en aws.

a continuación daremos respuesta a las preguntas planteadas en el plan de pruebas 


### 1) Determinar el limite de conversiones por minuto que puede manejar el sistema sin degrarse en diferentes infraestructuras.

![Instancias GCP](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/61a0edfa-90f2-4c16-9ed0-e0dabcdd5727)


La infrestructura compuesta por 
4 maquinas corriendo en GCP

1 maquina corriendo en AWS
  maquina tipo t2.medium

Nos permitió llegar a un **maximo de 2 conversiones por minuto** teniendo en cuenta que la intancia del worker se degrada rápidamente después de completar la segunda tarea de conversión.


### 2) Determinar el número de conversiones por minuto que puede manejar el sistema en operación normal en diferentes infraestructuras.

Como esta es la segunda entrega, solo se podrá obtener datos relevantes para este item a partir de las tercera entrega.

### 3) Determinar el número de conversiones por minuto que puede manejar el sistema en operación degradada en diferentes infraestructuras.

actualmente el sistema soporta solo 1 video por minuto ya que despues de realizar **2** operaciones al worker le toma en promedio **130 segundos** en procesar el siguiente video.

### 4) Registrar el porcentaje de peticiones fallidas cuando el sistema este en operación normal.

![SalidaK6](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/76cf65c1-98ba-4ad5-b113-f3f7c30b80dd)

Durante la ejecución de las pruebas en cada una de las iteraciones el componente web_server_01 fué capaz de procesar todas las peticiones sin reportar fallos, solo se vieron incrementos en los tiempos de respuesta cuando el sistema empieza a degradarse. lo cual nos permite deducir que para esta entrega y esta arquitectura del sistema el porcentaje de peticiones fallidas (tiempo respuesta > 500ms) en el componente web es del **2%**.

### 5) Registrar el porcentaje de peticiones fallidas cuando el sistema este en operación degradada.

A pesar de que incrementamos el número de iteraciones y el número usuarios concurrentes, el componentre web nunca rechazó una petición, sin embargo los tiempos de respuesta tienen ligeros aumentos cuando el sistema empieza a dregradarse. lo cual nos lleva a pensar que con la configuración actual tenemos alta disponibilidad de la capa web con valores cercanos al 98% de las peticiones con tiempo de respuesta menor a 500ms.
Esperamos ver cambios en este comportamiento en las siguientes entregas. 

### 6) Determinar la cantidad de usuarios concurrentes que puede manejar el sistema sin degrarse en diferentes infraestructuras.

Altualmente enviamos diferentes configuraciones de usuarios concurrentes con los siguientes resultados.
|usuarios concurrentes | requests |capa web| worker|estado del sistema |
|-|-|--|-|--|
|1 usuario |3 iteraciones |normal, latencia < 379.28ms|normal|normal|
|1 usuario | 4 iteraciones|normal, latencia < 455ms|aumento en 50% en tiempos de conversión de video|empieza a degradarse la capa batch|  
|2 usuarios concurrentes| 3 iteraciones|leve aumento, latencia < 488ms|aumento en 100% en tiempos de conversión de video| empieza a degradarse capa batch|
|5 usuarios concurrentes| 10 iteraciones|aumento tiempo de respuesta, latencia < 511.36ms|degradado|degradado| 


### 7) Determinar la cantidad de usuarios concurrentes que puede manejar el sistema en operación degradada en diferentes infraestructuras.

Actualmente vemos que a partir de 2 usuarios concurrentes y 3 iteraciones el sistema empieza degradarse.

### 8) Determinar el promedio de tiempo de respuesta del componente API al subir archivos cuando sistema esta en operación normal en diferentes infraestructuras.

En promedio los tiempos de respuesta del componente API (capa web) es de **455ms**

### 9) Determinar el promedio de tiempo de respuesta del componente Worker-Converter al convertir archivos cuando sistema esta en operación normal en diferentes infraestructuras.

En promedio los tiempos de respuesta del componente Worker (capa batch) es de **27 segundos** para las primeras iteraciones sistema en operacion normal
En promedio los tiempos de respuesta del componente Worker (capa batch) es de **76.5 segundos** ùltimas iteraciones sistema en operacion degradado


###  10) Comparar los resultados en diferentes infraestructuras, tradicional, nube publica, nube privada y escalable.

esta comparación solo se podrá realizar a partir de la tercera entrega.



### Uso de cpu 
![UsoDeCPU](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/8dfc4c96-e33a-46e3-ac9f-58094b154525)


### SLI
indicador de nivel de servicio (SLI)

web: latencia, tiempo de respuesta de cada request menor a 500ms
batch: latencia, tiempo que transcurre en convertir el formato del video.

### SLO
objetivo de nivel de servicio (SLO)

web: 98% de las peticiones debe responder en menos de 500 ms.
batch: 

### SLA
acuerdo de nivel de servicio (SLA)

por determinar en las siguientes iteraciones dado que depende de los SLI y SLO.


