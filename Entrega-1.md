# Requisitos de desarrollo y despliegue (Arquitectura)
**Vista de contexto Modelo de contexto**

[Diagrama de contexto](https://lucid.app/lucidchart/dce21455-b87c-4022-af1e-5f4551f8547c/edit?invitationId=inv_a45ff68e-5f5e-4b0e-9c64-572bee4b65e9&referringApp=slack&page=0_0#)

<img width="669" alt="Screenshot 2023-10-21 at 10 38 04 AM" src="https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/8811999/5193a8aa-b328-4dc9-8d37-fd7446db17dd">

Este diagrama de contexto presenta un sistema único y un actor que interactúa con él. No hay interacciones del sistema con otros sistemas externos en este contexto particular.

**Vista funcional Modelo de componentes**

Se observan los componentes principales de la aplicación, Api,converter_worker, el componente de mensajeria (redis) y la base de datos.
tambien se muestran los conectores síncronos para las peticiones rest y asíncronos parael envío de mensajes a redis.

![Diagrama Componentes](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/f1a7755c-fc88-43ba-829c-2f606f08efe7)

**Vista de concurrencia Diagrama de concurrencia**

se muestran los procesos necesarios para completar el flujo de convertir archivos de un formato a otro.
es importante resaltar que el componente **converter_worker** (process group) es el que tendrá la carga de trabajo mas grande y del que se podrían crear varias instancias. 

![Diagrama Concurrencia](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/883ab658-f8a2-4b21-85d2-a2bede83a35c)

**Vista información Diagrama de información** 

Se muestra el flujo de la información a traves de la aplicación desde que se envía el request, pasando por el componente de mensajería hasta la descarga del archivo con formato nuevo. 

![informacion informacion](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/ea5331d7-77d4-418f-ba95-000bf665a3ba)


**Vista de despliegue Modelo de despligue**
[Diagrama de despliegue](https://lucid.app/lucidchart/77bbbb3e-dd2b-47c2-abea-309526c31196/edit?invitationId=inv_4b126c42-0f00-4389-aa09-f047c77457b7&referringApp=slack&page=0_0#)

<img width="1246" alt="Screenshot 2023-10-21 at 12 01 24 PM" src="https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/8811999/fc4fd482-564f-4833-bee6-0acf0f5ddb2f">




# Analisis de capacidad (plan de pruebas)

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

**Requisitos previos**
La aplicación para convertir entre los formatos de video: MP4 - WEBM - AVI - MPEG – WMV funcionando en ambiente local con docker y con Postman
[Video Converter](https://github.com/leinaro/MISW-4204-2023-15-video-converter)

**Proposito del experimento**
Evaluar el rendimiento de la aplicación de conversión de formatos de video (MP4 - WEBM - AVI - MPEG – WMV) para determinar tiempos de respuesta, usuarios concurrentes y las cargas de trabajo que el sistema puede manejar de manera eficiente y sin degradación del rendimiento en diferentes ambientes e infraestructuras.

**Restricciones de las pruebas​**
* Los archivos deben pesar entre 15 mb y 50 mb.
* El tiempo de carga de archivos se considera degradado si toma más de 10 segundos.
* El tiempo de conversion se considera degradado si toma más de 1 minuto.
* Las pruebas se repetiran 3 veces.

**Elementos de arquitectura involucrados​**
* Componente `api`: este componente se encarga de recibir las peticiones del usuario, para los escenarios de prueba registrados cargar archivos y convertirlos. Con el endpoint `/task` el usuario podrá subir un archivo y especificar el formato de conversion deseado, el componente API guardara en la `base de datos postgres` una referencia a la tarea solucitada y creara el mensaje en la cola de mensajeria de `Redis`, que sera resuelto más adelante por el componente `worker_converter`
* Componente `worker_converter`: este componente se encarga de leer las peticiones creadas en `Redis` con `Celery` y realizar la operación respectiva de conversión, leyendo el archivo y actualizando la tarea en la `base de datos postgres`, conviertiendolo por medio del uso de la libreria `ffmpeg` al formato especificado por el usuario, y guardando el archivo resultante y actualizando la tarea en la `base de datos postgres`.


**Punto de sensibilidad​**

El punto de sensibilidad será el componente worker_converter que estará tomando todos los archivos de la cola de mensajeria, los convertira al formato seleccionado y los guardará en la base de datos, de manera que este sera nuestra cuello de botella.

**Escenarios de prueba**

* Cargar archivos 
  * Incrementar gradualmente la carga de trabajo de endpoint de subida de archivos entre MP4 - WEBM - AVI - MPEG – WMV desde 10 archivos minuto hasta alcanzar 1000 archivos por minuto o alcanzar el 70% de la capacidad de la CPU.
* Convertir archivos
  * Incrementar gradualmente la carga de trabajo de conversiones aleatorias entre MP4 - WEBM - AVI - MPEG – WMV desde 10 conversiones por minuto hasta alcanzar hasta alcanzar el 70% de la capacidad de la CPU para determinar cuantas conversiones por minuto puede ejecutar el sistema antes de empezar a degradarse.
  * Incrementar la carga de trabajo de conversiones aleatorias entre MP4 - WEBM - AVI - MPEG – WMV sobre el 70% de la capacidad de la CPU para determinar si se producen bloqueos, fallos o el sistema logra recuperarse.
  * Incrementar gradualmente la carga de trabajo de conversiones aleatorias entre MP4 - WEBM - AVI - MPEG – WMV desde 10 conversiones por minuto hasta alcanzar hasta alcanzar el 70% de la capacidad de la CPU y mantenerla por 5 minutos para determinar para determinar si se producen si hay cambios en los tiempos de conversion.

**Herramientas**

Se ha definido la implementación de la herramienta **K6** para llevar a cabo las pruebas de carga, junto con **Glances** para supervisar el estado de la máquina durante la ejecución de dichas pruebas.

En cuanto a Glances, es una herramienta de supervisión multiplataforma que tiene como objetivo presentar la máxima información a través de una interfaz basada en curses o web.

Por otro lado, Grafana k6 es una herramienta de pruebas de carga de código abierto que facilita las pruebas de rendimiento y aumenta la productividad para los equipos de ingeniería.
k6 es gratuito, centrado en el desarrollador y extensible.


Resultados esperados
Aquí tienes ejemplos de resultados esperados para el plan de pruebas que has descrito:

1. **Determinar el límite de conversiones por minuto en diferentes infraestructuras:**
   - Infraestructura en docker: El sistema puede manejar 300 conversiones por minuto antes de degradarse.
   - Infraestructura en cloud: El sistema puede manejar 500 conversiones por minuto antes de degradarse.

2. **Determinar el número de conversiones por minuto en operación normal en diferentes infraestructuras:**
   - Infraestructura en docker: El sistema maneja 250 conversiones por minuto sin degradación.
   - Infraestructura en cloud: El sistema maneja 400 conversiones por minuto sin degradación.

3. **Determinar el número de conversiones por minuto en operación degradada en diferentes infraestructuras:**
   - Infraestructura en docker: El sistema puede manejar 600 conversiones por minuto antes de degradarse en condiciones degradadas.
   - Infraestructura en cloud: El sistema puede manejar 700 conversiones por minuto antes de degradarse en condiciones degradadas.

4. **Registrar el porcentaje de peticiones fallidas en operación normal:**
   - En Infraestructura en Docker, el sistema registra un 5% de peticiones fallidas en operación normal.
   - En Infraestructura en cloud, el sistema registra un 3% de peticiones fallidas en operación normal.

5. **Registrar el porcentaje de peticiones fallidas en operación degradada:**
   - En Infraestructura en docker, el sistema registra un 10% de peticiones fallidas en operación degradada.
   - En Infraestructura en cloud, el sistema registra un 8% de peticiones fallidas en operación degradada.

6. **Determinar la cantidad de usuarios concurrentes en diferentes infraestructuras:**
   - Infraestructura en docker: El sistema puede manejar 500 usuarios concurrentes sin degradación.
   - Infraestructura en cloud: El sistema puede manejar 800 usuarios concurrentes sin degradación.

7. **Determinar la cantidad de usuarios concurrentes en operación degradada en diferentes infraestructuras:**
   - Infraestructura en docker: El sistema puede manejar 1000 usuarios concurrentes antes de degradarse en condiciones degradadas.
   - Infraestructura en cloud: El sistema puede manejar 1200 usuarios concurrentes antes de degradarse en condiciones degradadas.

8. **Determinar el promedio de tiempo de respuesta del componente API al subir archivos en operación normal en diferentes infraestructuras:**
   - En Infraestructura en docker, el promedio de tiempo de respuesta es de 500 ms.
   - En Infraestructura en cloud, el promedio de tiempo de respuesta es de 450 ms.

9. **Determinar el promedio de tiempo de respuesta del componente Worker-Converter al convertir archivos en operación normal en diferentes infraestructuras:**
   - En Infraestructura en docker, el promedio de tiempo de respuesta es de 2000 ms.
   - En Infraestructura en cloud, el promedio de tiempo de respuesta es de 1800 ms.

