# Documento entrega 4 Autoscaling
# Requisitos de desarrollo y despliegue (Arquitectura)
**Vista de contexto Modelo de contexto**

[Diagrama de contexto](https://lucid.app/lucidchart/dce21455-b87c-4022-af1e-5f4551f8547c/edit?invitationId=inv_a45ff68e-5f5e-4b0e-9c64-572bee4b65e9&referringApp=slack&page=0_0#)

<img width="669" alt="Screenshot 2023-10-21 at 10 38 04 AM" src="https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/8811999/5193a8aa-b328-4dc9-8d37-fd7446db17dd">

Este diagrama de contexto presenta un sistema único y un actor que interactúa con él. No hay interacciones del sistema con otros sistemas externos en este contexto particular.

**Vista funcional Modelo de componentes**

Se observan los componentes principales de la aplicación, Api,converter_worker, el componente de mensajeria (pub/sub) y la base de datos cloud SQL.
tambien se muestran los conectores síncronos para las peticiones rest y asíncronos para el envío de mensajes a pub/sub.

![Diagrama Componentes](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/9a33fa18-133d-44a6-8a32-f17673792002)

**Vista de concurrencia Diagrama de concurrencia**

se muestran los procesos necesarios para completar el flujo de convertir archivos de un formato a otro.
es importante resaltar que el componente **converter_worker** (process group) es el que tendrá la carga de trabajo mas grande y del que se podrían crear varias instancias. 


![Diagrama Concurrencia](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/018edacf-c72d-465c-bea8-b420887ca355)

**Vista información Diagrama de información** 

Se muestra el flujo de la información a traves de la aplicación desde que se envía el request, pasando por el balanceador de carga y por el  componente de mensajería  (pub/sub) hasta la descarga del archivo con formato nuevo. 


![informacion informacion](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/dd3bcbe6-874b-4f93-92b1-c96bd1c0afb6)

**Vista de despliegue Modelo de despligue**

![Diagrama de despliegue](https://github.com/leinaro/MISW-4204-2023-15-video-converter/assets/123895702/1a04081e-26ff-4c5c-8339-c448f9ebf4ad)

