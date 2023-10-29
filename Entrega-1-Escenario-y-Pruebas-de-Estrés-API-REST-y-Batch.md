# documento entrega 1

[Escenario y Pruebas de Estrés API REST y Batch.pdf](https://github.com/leinaro/MISW-4204-2023-15-video-converter/files/13064821/Escenario.y.Pruebas.de.Estres.API.REST.y.Batch.pdf)

# Analisis de capacidad (plan de pruebas)

_**Proposito del experimento**_

Evaluar el rendimiento de la aplicación de conversión de formatos de video (MP4 - WEBM - AVI - MPEG – WMV) para determinar tiempos de respuesta, usuarios concurrentes y las cargas de trabajo que el sistema puede manejar de manera eficiente y sin degradación del rendimiento en diferentes ambientes e infraestructuras.

_**Objetivos**_

* Determinar el **limite de conversiones por minuto** que puede manejar el sistema **sin degrarse** en diferentes infraestructuras. 
* Determinar el **número de conversiones por minuto** que puede manejar el sistema en **operación normal** en diferentes infraestructuras.
* Determinar el **número de conversiones por minuto** que puede manejar el sistema en **operación degradada** en diferentes infraestructuras.
* Registrar el **porcentaje de peticiones fallidas** cuando el sistema este en **operación normal**.
* Registrar el **porcentaje de peticiones fallidas** cuando el sistema este en **operación degradada**.
* Determinar la **cantidad de usuarios concurrentes** que puede manejar el sistema **sin degrarse** en diferentes infraestructuras. 
* Determinar la **cantidad de usuarios concurrentes** que puede manejar el sistema en **operación degradada** en diferentes infraestructuras.
* Determinar el **promedio de tiempo de respuesta** del componente API al subir archivos cuando sistema esta en **operación normal** en diferentes infraestructuras. 
* Determinar el **promedio de tiempo de respuesta** del componente Worker-Converter al convertir archivos cuando sistema esta en **operación normal** en diferentes infraestructuras. 
* Comparar los resultados en diferentes infraestructuras, tradicional, nube publica, nube privada y escalable.

_**Requisitos previos**_

La aplicación para convertir entre los formatos de video: MP4 - WEBM - AVI - MPEG – WMV funcionando en ambiente local con docker y con Postman
[Video Converter](https://github.com/leinaro/MISW-4204-2023-15-video-converter)

_**Restricciones de las pruebas​**_

* Los archivos deben pesar entre 15 mb y 50 mb.
* El tiempo de carga de archivos se considera degradado si toma más de 10 segundos.
* El tiempo de conversion se considera degradado si toma más de 1 minuto.
* Las pruebas se repetiran 3 veces.

_**Elementos de arquitectura involucrados​**_

* Componente `api`: este componente se encarga de recibir las peticiones del usuario, para los escenarios de prueba registrados cargar archivos y convertirlos. Con el endpoint `/task` el usuario podrá subir un archivo y especificar el formato de conversion deseado, el componente API guardara en la `base de datos postgres` una referencia a la tarea solicitada y creara el mensaje en la cola de mensajeria de `Redis`, que sera resuelto más adelante por el componente `worker_converter`
* Componente `worker_converter`: este componente se encarga de leer las peticiones creadas en `Redis` con `Celery` y ejecutará el comando respectivo de conversión, leyendo el archivo y actualizando la tarea en la `base de datos postgres`, conviertiendolo por medio del uso de la libreria `ffmpeg` al formato especificado por el usuario, guardando el archivo resultante y actualizando la tarea en la `base de datos postgres`.


_**Punto de sensibilidad​**_

El punto de sensibilidad será el componente `worker_converter` que estará tomando todos los mensajas de la cola de mensajeria, para ejecutar las operaciones de conversion. 

_**Escenarios de prueba**_

* Cargar archivos 
  * Incrementar gradualmente la carga de trabajo de endpoint de subida de archivos entre MP4 - WEBM - AVI - MPEG – WMV desde 10 archivos minuto hasta alcanzar 1000 archivos por minuto o alcanzar el 70% de la capacidad de la CPU.
* Convertir archivos
  * Incrementar gradualmente la carga de trabajo de conversiones aleatorias entre MP4 - WEBM - AVI - MPEG – WMV desde 10 conversiones por minuto hasta alcanzar hasta alcanzar el 70% de la capacidad de la CPU para determinar cuantas conversiones por minuto puede ejecutar el sistema antes de empezar a degradarse.
  * Incrementar la carga de trabajo de conversiones aleatorias entre MP4 - WEBM - AVI - MPEG – WMV sobre el 70% de la capacidad de la CPU para determinar si se producen bloqueos, fallos o el sistema logra recuperarse.
  * Incrementar gradualmente la carga de trabajo de conversiones aleatorias entre MP4 - WEBM - AVI - MPEG – WMV desde 10 conversiones por minuto hasta alcanzar hasta alcanzar el 70% de la capacidad de la CPU y mantenerla por 5 minutos para determinar para determinar si se producen si hay cambios en los tiempos de conversion.

_**Herramientas**_

Se ha definido la implementación de la herramienta **K6** para llevar a cabo las pruebas de carga, junto con **Glances** para supervisar el estado de la máquina durante la ejecución de dichas pruebas.

En cuanto a Glances, es una herramienta de supervisión multiplataforma que tiene como objetivo presentar la máxima información a través de una interfaz basada en curses o web.

Por otro lado, Grafana k6 es una herramienta de pruebas de carga de código abierto que facilita las pruebas de rendimiento y aumenta la productividad para los equipos de ingeniería.
k6 es gratuito, centrado en el desarrollador y extensible.


_**Resultados esperados**_

1. **Determinar el límite de conversiones por minuto en diferentes infraestructuras:**
   - Infraestructura tradicional: El sistema puede manejar 300 conversiones por minuto antes de degradarse.
   - Infraestructura cloud: El sistema puede manejar 500 conversiones por minuto antes de degradarse.

2. **Determinar el número de conversiones por minuto en operación normal en diferentes infraestructuras:**
   - Infraestructura tradicional: El sistema maneja 250 conversiones por minuto sin degradación.
   - Infraestructura cloud: El sistema maneja 400 conversiones por minuto sin degradación.

3. **Determinar el número de conversiones por minuto en operación degradada en diferentes infraestructuras:**
   - Infraestructura tradicional: El sistema puede manejar 600 conversiones por minuto antes de degradarse en condiciones degradadas.
   - Infraestructura cloud: El sistema puede manejar 700 conversiones por minuto antes de degradarse en condiciones degradadas.

4. **Registrar el porcentaje de peticiones fallidas en operación normal:**
   - En Infraestructura tradicional, el sistema registra un 5% de peticiones fallidas en operación normal.
   - En Infraestructura cloud, el sistema registra un 3% de peticiones fallidas en operación normal.

5. **Registrar el porcentaje de peticiones fallidas en operación degradada:**
   - En Infraestructura tradicional, el sistema registra un 10% de peticiones fallidas en operación degradada.
   - En Infraestructura cloud, el sistema registra un 8% de peticiones fallidas en operación degradada.

6. **Determinar la cantidad de usuarios concurrentes en diferentes infraestructuras:**
   - Infraestructura tradicional: El sistema puede manejar 500 usuarios concurrentes sin degradación.
   - Infraestructura cloud: El sistema puede manejar 800 usuarios concurrentes sin degradación.

7. **Determinar la cantidad de usuarios concurrentes en operación degradada en diferentes infraestructuras:**
   - Infraestructura tradicional: El sistema puede manejar 1000 usuarios concurrentes antes de degradarse en condiciones degradadas.
   - Infraestructura cloud: El sistema puede manejar 1200 usuarios concurrentes antes de degradarse en condiciones degradadas.

8. **Determinar el promedio de tiempo de respuesta del componente API al subir archivos en operación normal en diferentes infraestructuras:**
   - En Infraestructura tradicional, el promedio de tiempo de respuesta es de 500 ms.
   - En Infraestructura cloud, el promedio de tiempo de respuesta es de 450 ms.

9. **Determinar el promedio de tiempo de respuesta del componente Worker-Converter al convertir archivos en operación normal en diferentes infraestructuras:**
   - En Infraestructura tradicional, el promedio de tiempo de respuesta es de 2000 ms.
   - En Infraestructura cloud, el promedio de tiempo de respuesta es de 1800 ms.

