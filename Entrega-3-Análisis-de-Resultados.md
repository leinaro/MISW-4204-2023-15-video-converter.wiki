# Resultados de la ejecución de las pruebas

Este documento fué construido a partir de la sesión registrada en el siguiente video:

- [Entrega 3 - Video sustentación semana 3](https://uniandes-my.sharepoint.com/personal/ia_rojas2_uniandes_edu_co/_layouts/15/stream.aspx?id=%2Fpersonal%2Fia%5Frojas2%5Funiandes%5Fedu%5Fco%2FDocuments%2FCloud%2Fentrega%205%2Emp4&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0RpcmVjdCJ9fQ&ga=1&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview)

Se realizaron diferentes ejecuciones de las pruebas,  la primera para determinar si realmente se estaban creando nuevas instancias de ComputeEngine
se modificó el ajuste de escala automático para que autoescalara cuando se supera el 10% de Uso de CPU luego ejecutamos las pruebas de carga utilizando la herramienta K6 desde el servidor en aws.

![image](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/b9bd63aa-848c-41ec-a08f-6ecce4a3817f)


Altualmente enviamos diferentes configuraciones de usuarios concurrentes y tiupos de peticiones con los siguientes resultados.

### Prueba de autoescalamiento 

Se comprobó que se estaban creando las 3 instancias cuando se superaba el 10% de uso de CPU

|usuarios concurrentes | requests |capa web|Ajuste de escala Uso de CPU|estado del sistema |
|-|-|--|-|--|
|1 usuario |2 iteraciones |normal, latencia < 300.28ms|10%|normal - 1 instacia|
|5 usuarios | 10 iteraciones|normal, latencia < 425.19ms|10%|normal - 2 instancias|  
|5 usuarios | 100 iteraciones|normal, latencia < 425.19ms|10%|normal - 3 instancias| 

2 instancias 10% de uso de CPU
![image](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/871d98aa-5af4-4650-90bf-f411665e2450)

3 instancias 10% de uso de CPU
![image](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/27637709-8220-4280-b32c-ebbec3583b99)


### Prueba real autoescalamiento Rango de 70% de uso de CPU 
|usuarios concurrentes | requests| typo request |capa web|Ajuste de escala Uso de CPU|estado del sistema |
|-|-|--|--|-|--|
|1 usuario |2 iteraciones | login + video Upload|normal, latencia < 300 ms|70%|normal - 1 instacia|
|5 usuarios | 10 iteraciones|login + video Upload|normal, latencia < 400 ms|70%|normal - 1 instancia|  
|5 usuarios | 100 iteraciones|login + video Upload|normal, latencia < 400 ms|70%|normal - 1 instancia| 
|7 usuarios | 500 iteraciones|login + video Upload|normal, latencia < 400 ms|70%|normal - 1 instancia| 
|14 usuarios | 1000 iteraciones|login + video Upload|normal, latencia < 400 ms|70%|normal - 1 instancia| 
|21 usuarios | 1500 iteraciones|login + video Upload|normal, latencia < 400 ms|70%|normal - 1 instancia| 
|28 usuarios | 2000 iteraciones|login + video Upload|normal, latencia < 400 ms|70%|normal - 1 instancia| 
|35 usuarios | 3500 iteraciones|login + video Upload|normal, latencia < 400 ms|70%|normal - 1 instancia| 

Como se muestra en la tabla, creamos 5 instancias de ec2 en aws y cada instancia soportaba un maximo de 7 usuarios concurrentes con 500 iteraciones 
al ejecutar los test no se superaba el ajuste de escala configurado (Uso de CPU del 70%)

Por tal motivo creamos una nueva instancia de Aws y configuramos K6 para que enviara 60 mil peticiones con 20 mil usuarios concurrentes pero solo haciendo Login.

## Caso Especial
|usuarios concurrentes | requests| typo request |capa web|Ajuste de escala Uso de CPU|estado del sistema |
|-|-|--|--|-|--|
|20000 usuarios | 60000 iteraciones|login|normal, latencia < 400 ms|70%|normal - 3 instancia| 
  
Al lanzar las pruebas con las 6 maquinas de Aws pudimos superar el rango del 70% de uso de CPU  y se crearon las instancias de compute engine.
 
![image](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/53f3aaaf-6b54-4154-8c78-5cf5ea74b9df)

![image](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/abe42c84-f87c-43b4-86f5-7a1194836359)




A continuación daremos respuesta a algunas de las preguntas planteadas en el plan de pruebas 

### 1) Determinar el usuarios concurrentes que puede manejar la capa web del sistema sin degrarse.

pudimos comprobar que el sistema soporta al menos 35 usuarios concurrentes enviando un total de 3500 peticiones de login + upload de video de 7 MB en condiciones normales de operación, es decir sin superar el 70% de uso de CPU del grupo de instancias.

Solo al agregar 20 mil usuaros concurrentes enviando 60 mil peticiones de login logramos que se crearan las nuevas instancias de compute engine en el grupo de instancias.
 

### 2) Determinar el promedio de tiempo de respuesta del componente API al subir archivos cuando sistema esta en operación normal en diferentes infraestructuras.

En promedio los tiempos de respuesta del componente API (capa web) es de **455ms**


### Tiempo promedio para terminar (bajar) instancias cuando el Uso de CPU disminuye.
15 minutos

### SLI
indicador de nivel de servicio (SLI)

web: latencia, tiempo de respuesta de cada request menor a 500ms

### SLO
objetivo de nivel de servicio (SLO)

web: 98% de las peticiones debe responder en menos de 500 ms.


### SLA
acuerdo de nivel de servicio (SLA)

Esperamos poder describir algún SLA despues de las pruebas de escalamiento de la capa batch.

