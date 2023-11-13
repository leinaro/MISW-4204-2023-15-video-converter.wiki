# Documento entrega 3 Autoscaling


# Requisitos de desarrollo y despliegue (Arquitectura)
**Vista de contexto Modelo de contexto**

[Diagrama de contexto](https://lucid.app/lucidchart/dce21455-b87c-4022-af1e-5f4551f8547c/edit?invitationId=inv_a45ff68e-5f5e-4b0e-9c64-572bee4b65e9&referringApp=slack&page=0_0#)

<img width="669" alt="Screenshot 2023-10-21 at 10 38 04 AM" src="https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/8811999/5193a8aa-b328-4dc9-8d37-fd7446db17dd">

Este diagrama de contexto presenta un sistema único y un actor que interactúa con él. No hay interacciones del sistema con otros sistemas externos en este contexto particular.

**Vista funcional Modelo de componentes**

Se observan los componentes principales de la aplicación, Api,converter_worker, el componente de mensajeria (pub/sub) y la base de datos cloud SQL.
tambien se muestran los conectores síncronos para las peticiones rest y asíncronos para el envío de mensajes a pub/sub.

![Diagrama Componentes](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/298c7ba5-5f7a-46a9-a53c-13918b0cbcc4)


**Vista de concurrencia Diagrama de concurrencia**

se muestran los procesos necesarios para completar el flujo de convertir archivos de un formato a otro.
es importante resaltar que el componente **converter_worker** (process group) es el que tendrá la carga de trabajo mas grande y del que se podrían crear varias instancias. 

![Diagrama Concurrencia](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/c3c7104a-5f20-46f6-b8e1-676fbba05fdd)

**Vista información Diagrama de información** 

Se muestra el flujo de la información a traves de la aplicación desde que se envía el request, pasando por el componente de mensajería hasta la descarga del archivo con formato nuevo. 

![informacion informacion](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/ea5331d7-77d4-418f-ba95-000bf665a3ba)


**Vista de despliegue Modelo de despligue**

![Diagrama de despliegue](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/23e09f52-f63c-4eb8-b6cd-ac4f0ab4c43f)



<img width="1246" alt="Screenshot 2023-10-21 at 12 01 24 PM" src="https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/8811999/fc4fd482-564f-4833-bee6-0acf0f5ddb2f">