# Requisitos de desarrollo y despliegue

# Analisis de capacidad
## Plan de análisis de capacidad
**Objetivos**
* Determinar el limite de conversiones por minuto que el sistema puede manejar sin degrarse en diferentes infraestructuras. 
* Determinar el número de conversiones por minuto que el sistema puede manejar en estado normal en diferentes infraestructuras.
* Determinar el número de conversiones por minuto que el sistema puede manejar en estado degradado en diferentes infraestructuras.
* Registrar el porcentaje de peticiones fallidas cuando el sistema este en operación normal.
* Registrar el porcentaje de peticiones fallidas cuando el sistema este en operación degradada.

**Requisitos previos**
La aplicación para convertir entre los formatos de video: MP4 - WEBM - AVI - MPEG – WMV funcionando en ambiente local con docker y con Postman
(Video Converter)[https://github.com/leinaro/MISW-4204-2023-15-video-converter]

**Proposito del experimento**
Evaluar el rendimiento de la aplicación de conversión de formatos de video (MP4 - WEBM - AVI - MPEG – WMV) para determinar las cargas de trabajo que el sistema puede manejar de manera eficiente y sin degradación del rendimiento en diferentes infraestructuras.

**Restricciones de las pruebas​**
* Los archivos deben pesar entre 15 mb y 50 mb.
* El tiempo de carga de archivos se considera degradado si toma más de 1 minuto.
* El tiempo de conversion se considera degradado si toma más de 3 minutos.
* Las pruebas se repetiran 5 veces.

**Elementos de arquitectura involucrados​**
* Componente `worker_converter`
* Componente `api`

**Punto de sensibilidad​**
El punto de sensibilidad será el componente worker_converter que estará tomando todos los archivos de la cola de mensajeria, los convertira al formato seleccionado y los guardará en la base de datos, de manera que este sera nuestra cuello de botella.

**Escenarios de prueba**

* Cargar archivos 
  * Incrementar gradualmente la carga de trabajo de endpoint de subida de archivos entre MP4 - WEBM - AVI - MPEG – WMV desde 10 archivos minuto hasta alcanzar 1000 archivos por minuto o alcanzar el 70% de la capacidad de la CPU.
* Convertir archivos
  * Incrementar gradualmente la carga de trabajo de conversiones aleatorias entre MP4 - WEBM - AVI - MPEG – WMV desde 10 conversiones por minuto hasta alcanzar hasta alcanzar el 70% de la capacidad de la CPU para determinar cuantas conversiones por minuto puede ejecutar el sistema antes de empezar a degradarse.
  * Incrementar la carga de trabajo de conversiones aleatorias entre MP4 - WEBM - AVI - MPEG – WMV sobre el 70% de la capacidad de la CPU para determinar si se producen bloqueos, fallos o el sistema logra recuperarse.
  * Incrementar gradualmente la carga de trabajo de conversiones aleatorias entre MP4 - WEBM - AVI - MPEG – WMV desde 10 conversiones por minuto hasta alcanzar hasta alcanzar el 70% de la capacidad de la CPU y mantenerla por 5 minutos para determinar para determinar si se producen si hay cambios en los tiempos de conversion.


