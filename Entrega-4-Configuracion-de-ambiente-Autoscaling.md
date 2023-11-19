# Configuración de Autoescalado en GCP para capa Batch

Este documento detalla los pasos para configurar una plantilla de instancia en Google Cloud Platform (GCP), que será utilizada para autoescalado en un grupo de instancias gestionadas. La configuración base incluye una VM y Docker con la app del worker.

## Pre-requisitos

- Tener una cuenta de Google Cloud Platform.
- Una instancia de VM en GCP ya configurada Docker con la app worker, configurado para correr apenas empieza la VM.
- Acceso a la consola de GCP con permisos adecuados para crear imágenes, plantillas de instancia, grupos de instancias y configurar el balanceador de carga.

## Paso 1: Crear una Imagen de Disco Personalizada

1. **Detener la Instancia VM**:
   - Navega a `Compute Engine -> VM instances`.
   - Detén la instancia VM que se usará como base para la imagen en este caso worker.

2. **Crear la Imagen**:
   - Ve a `Compute Engine -> Images`.
   - Haz clic en `Create Image`.
   - Asigna un nombre a la imagen.
   - En `Source`, selecciona el disco de tu instancia VM en este caso worker.
   - Haz clic en `Create` para generar la imagen.

## Paso 2: Crear la Plantilla de Instancia

1. **Acceder a Plantillas de Instancia**:
   - En la consola de GCP, ve a `Compute Engine -> Instance templates`.
   - Haz clic en `Create instance template`.

2. **Configurar la Plantilla**:
   - Asigna un nombre a tu plantilla.
   - En `Machine type`, selecciona el tipo de máquina deseado en este caso small.
   - En `Boot disk`, selecciona la imagen personalizada creada.

## Paso 3: Crear un Grupo de Instancias Gestionadas

1. **Configurar el Grupo de Instancias**:
   - Ve a `Compute Engine -> Instance groups`.
   - Haz clic en `Create instance group`.
   - Selecciona `Managed instance group`.
   - Usa la plantilla de instancia creada.
   - Configura el autoescalado para que sea minimo 1 y maximo 3 (seleccionar automatico para quitar y colocar VMS).

## Paso 4: Pruebas de Autoescalado

- Se usara K6 para probar el autoescalado, este estara en una maquina virtual de EC2 en AWS
- Para poder obtener mejores resultados se usarán los grupos de instacia del web server y del worker.


## Paso 5: Configurar Cloud Storage

- Se usó el SDK de GCP para poder configurar el Cloud Storage, se creo un bucket y se configuro en el codigo.


# Configuración de Google Cloud Pub/Sub

Este documento proporciona una guía paso a paso para configurar y utilizar Google Cloud Pub/Sub en este proyecto.

## Pre-requisitos

- Una cuenta activa en Google Cloud Platform (GCP).
- El [Google Cloud SDK](https://cloud.google.com/sdk/docs/install) instalado y configurado en tu máquina local.
- proyecto configurado en el SDK de Google Cloud.
- authentificación configurada en el SDK de Google Cloud.


## Paso 1: Crear un Tópico y una Suscripción en Pub/Sub

1. **Crear un Tópico:**
   - Ve a la sección Pub/Sub en tu consola de GCP.
   - Crea un nuevo tópico proporcionando un nombre único.
   - en este caso se uso convert-video

2. **Crear una Suscripción:**
   - Una vez creado el tópico, crea una suscripción asociada a ese tópico.
   - Elige el tipo de suscripción según tus necesidades (pull o push).
   - en este caso se uso video-sub

## Paso 3: Configuración de Autenticación

1. **Crear una Cuenta de Servicio:**
   - En la consola de GCP, ve a IAM & Admin → Service Accounts.
   - Modifica la cuenta de servicio con los permisos necesarios (roles/pubsub.subscriber y roles/pubsub.publisher).

## Paso 4: Configuración del Entorno de Desarrollo

1. **Establecer Variables de Entorno:**
   - Configura la variable de entorno `GOOGLE_APPLICATION_CREDENTIALS` para que apunte al archivo JSON de la clave de la cuenta de servicio.
   - Ejemplo: `export GOOGLE_APPLICATION_CREDENTIALS="/ruta/a/tu/archivo/clave-servicio.json"`.

2. **Instalar las Dependencias de GCP:**
   - Asegúrate de que tu proyecto tenga las bibliotecas necesarias instaladas, como `google-cloud-pubsub`.
   - Puedes instalarlas usando pip: `pip install google-cloud-pubsub`.

#### - En el caso del proyecto actual se esta usando Docker, por lo que se debe agregar la dependencia en el archivo requirements.txt y luego construir la imagen. 
#### - En el caso del archivo .json se agrego en los servidores y se agrego la variable de entorno en el archivo Dockerfile.

## Paso 5: Implementación en el Código

1. **Publicar Mensajes:**
   - Implementa la lógica para publicar mensajes en el tópico de Pub/Sub.
   - Utiliza el cliente Pub/Sub de Google Cloud para crear y enviar mensajes.

```python
# pubsub config
publisher = pubsub_v1.PublisherClient()
topic_path = publisher.topic_path('id-proyecto', 'nombre-topico')

data = json.dumps({
                'input_path': input_path,
                'output_path': output_path,
                'conversion_type': conversion_type,
                'file_extension': file_extension,
                'task_id': task_id
            }).encode('utf-8')
future = publisher.publish(topic_path, data=data)
future.result()
```

2. **Consumir Mensajes:**
   - Implementa la lógica para consumir mensajes de la suscripción de Pub/Sub.
   - Configura el worker para procesar los mensajes recibidos.

```python
subscriber = pubsub_v1.SubscriberClient()
subscription_path = subscriber.subscription_path('id-proyecto', 'nombre-suscripcion')
streaming_pull_future = subscriber.subscribe(subscription_path, callback=callback)
```


