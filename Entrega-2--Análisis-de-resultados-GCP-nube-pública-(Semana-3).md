# Resultados de la ejecución de las pruebas

Este documento fué construido a partir de la sesión registrada en el siguiente video:

- [Entrega 2 - Video sustentación](https://uniandes-my.sharepoint.com/:v:/g/personal/ia_rojas2_uniandes_edu_co/EavcyEaHReRGk0CysnkfjsoBuKqmS3_P0xRJHsHKKkeWQw?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&e=BHUMIP)


Después de tener configuradas las máquinas virtuales de Compute engine (GCP) y Amazon EC2 procedimos a ejecutar las pruebas de carga utilizando la herramienta K6 desde el servidor en aws.

a continuación daremos respuesta a las preguntas planteadas en el plan de pruebas 


- 1) Determinar el limite de conversiones por minuto que puede manejar el sistema sin degrarse en diferentes infraestructuras.

![Instancias GCP](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/61a0edfa-90f2-4c16-9ed0-e0dabcdd5727)

```bash
La infrestructura compuesta por 
4 maquinas corriendo en GCP

1 maquina corriendo en AWS
  maquina tipo t2.medium

Nos permitió llegar a un maximo de 2 conversiones por minuto teniendo en cuenta que la intancia del worker se degrada rápidamente después de completar la segunda tarea de conversión.
```

- 2) Determinar el número de conversiones por minuto que puede manejar el sistema en operación normal en diferentes infraestructuras.
```bash
Como esta es la segunda entrega, solo se podrá obtener datos relevantes para este item a partir de las tercera entrega.
```
- 3) Determinar el número de conversiones por minuto que puede manejar el sistema en operación degradada en diferentes infraestructuras.
```bash
actualmente el sistema soporta solo 1 video por minuto ya que despues de realizar 2 operaciones al worker le toma en promedio 13o segundos en procesar el siguiente video.
```
- 4) Registrar el porcentaje de peticiones fallidas cuando el sistema este en operación normal.
```bash
El componente
```
- 5) Registrar el porcentaje de peticiones fallidas cuando el sistema este en operación degradada.
```bash

```
- 6) Determinar la cantidad de usuarios concurrentes que puede manejar el sistema sin degrarse en diferentes infraestructuras.
```bash

```
- 7) Determinar la cantidad de usuarios concurrentes que puede manejar el sistema en operación degradada en diferentes infraestructuras.
```bash

```
- 8) Determinar el promedio de tiempo de respuesta del componente API al subir archivos cuando sistema esta en operación normal en diferentes infraestructuras.
```bash

```
- 9) Determinar el promedio de tiempo de respuesta del componente Worker-Converter al convertir archivos cuando sistema esta en operación normal en diferentes infraestructuras.
```bash

```
- 10) Comparar los resultados en diferentes infraestructuras, tradicional, nube publica, nube privada y escalable.
```bash

```

![SalidaK6](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/76cf65c1-98ba-4ad5-b113-f3f7c30b80dd)



![UsoDeCPU](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/8dfc4c96-e33a-46e3-ac9f-58094b154525)



indicador de nivel de servicio (SLI)
cantidad de videos procesados por minuto.

objetivo de nivel de servicio (SLO)


acuerdo de nivel de servicio (SLA)



