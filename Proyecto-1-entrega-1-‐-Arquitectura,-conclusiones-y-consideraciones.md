# Documento entrega 1
[Proyecto 1 entrega 1 - Arquitectura, conclusiones y consideraciones.pdf](https://github.com/leinaro/MISW-4204-2023-15-video-converter/files/13064822/Proyecto.1.entrega.1.-.Arquitectura.conclusiones.y.consideraciones.pdf)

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


