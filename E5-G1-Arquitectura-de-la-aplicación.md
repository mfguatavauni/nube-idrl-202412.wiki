# Objetivo

### Desarrollar una Arquitectura de Backend Robusta y Escalable en la Nube:

* Diseñar una arquitectura de backend que satisfaga todas las funcionalidades necesarias para la plataforma web del FPV Enthusiast Tour - IDRL en un entorno en la nube.
* Asegurar la escalabilidad para gestionar eficientemente un gran número de usuarios y videos, aprovechando los recursos escalables disponibles en la nube.

# Funciones Clave

### Registro de Usuarios:

* Implementar un sistema de autenticación y gestión de usuarios en la nube que permita a los pilotos crear y administrar sus cuentas de manera segura.
* Integrar funcionalidades para la gestión de perfiles de usuario, incluyendo la capacidad de editar la información personal y restablecer contraseñas de forma segura.

### Gestión de Videos:

* Desarrollar endpoints para la carga, almacenamiento y recuperación de videos de carreras de drones FPV en un entorno en la nube.
* Implementar lógica para garantizar la validez y uniformidad de los videos, incluyendo la verificación de formatos y la imposición de límites de duración, aprovechando las capacidades de la nube para procesamiento de medios.

### Sistema de Votación:

* Crear endpoints para permitir a los usuarios votar por los videos que prefieran, utilizando servicios gestionados en la nube para gestionar la lógica de votación.
* Diseñar algoritmos eficientes para calcular y actualizar las clasificaciones de los videos en función de los votos recibidos, optimizando el procesamiento en la nube.

### Integración con la Base de Datos:
* Seleccionar y configurar una base de datos en la nube adecuada para almacenar la información de usuarios, videos y votos de manera segura y escalable.
* Implementar modelos de datos eficientes y relaciones entre entidades aprovechando las capacidades de las bases de datos en la nube para garantizar un acceso rápido y seguro a los datos.

### Gestión de Seguridad:

* Establecer medidas de seguridad robustas en la nube para proteger la plataforma contra ataques y accesos no autorizados, utilizando herramientas y servicios de seguridad gestionados.
* Implementar autenticación y autorización adecuadas en la nube para garantizar que solo los usuarios registrados puedan subir videos y votar de manera segura.

### Escalabilidad y Rendimiento:
* Diseñar la arquitectura del backend en la nube con enfoque en la escalabilidad horizontal para manejar picos de carga y futuras expansiones de manera eficiente.
* Optimizar consultas y operaciones de base de datos en la nube para garantizar un rendimiento óptimo incluso en condiciones de alta demanda, utilizando técnicas como el escalado automático de recursos.

# Descripción

El Documento de Arquitectura del Proyecto "Plataforma Web FPV Enthusiast Tour - IDRL" es una pieza fundamental para dirigir el desarrollo de la aplicación dedicada a promover y gestionar carreras de drones FPV a nivel internacional en un entorno en la nube. Este documento ofrece una visión detallada sobre la estructura, componentes y funcionalidades del sistema, alineándolos con los objetivos y requisitos del proyecto en su nueva configuración en la nube.

El propósito principal de este documento es definir la arquitectura técnica necesaria para la implementación eficiente de la plataforma web del FPV Enthusiast Tour - IDRL en el entorno en la nube. Se enfocará en el desarrollo del backend de la plataforma, cubriendo aspectos críticos como el registro de usuarios, la gestión de videos, el sistema de votación, la integración con la base de datos, la seguridad y el rendimiento.

Además de proporcionar una descripción detallada de la arquitectura propuesta, incluyendo los componentes del sistema y la infraestructura tecnológica necesaria, este documento también funcionará como una herramienta de comunicación y referencia para todos los miembros del equipo de desarrollo. Facilitará una comprensión compartida de la arquitectura del sistema y fomentará la colaboración efectiva durante todas las etapas del desarrollo, asegurando una transición fluida hacia el entorno en la nube.

# Estructura del Documento

## 1. Información del equipo de desarrollo

|**Proyecto**| FPV Enthusiast Tour - IDRL | |
|-|-|-|
|**Grupo**|Grupo 1| |
| **Integrantes** | **Nombre** | **Rol** |
|| Angel Racini Meza | Scrum Master |
|| Miguel Fair Guatava Castiblanco | Desarrollador |
|| John Alexander Pardo Gonzalez | Desarrollador/Product Owner Proxi |
|| Sandra Guevara | Desarrollador / DevOps |

## 2. Contexto del Problema

El proyecto "Plataforma Web FPV Enthusiast Tour - IDRL" se enmarca en el ámbito de la promoción y gestión de carreras de drones FPV a nivel internacional. Este sector ha experimentado un notable crecimiento en los últimos años, impulsado por el aumento del interés en el deporte y la tecnología FPV, así como por la expansión de comunidades dedicadas a estas actividades.

La problemática principal radica en la necesidad de ofrecer una plataforma centralizada y eficiente para la participación de pilotos aficionados de drones FPV en el FPV Enthusiast Tour - IDRL. Actualmente, no existe una solución integral que permita a los pilotos exhibir sus videos de carreras, a los espectadores votar por sus favoritos, y a la IDRL seleccionar a los mejores pilotos para representar a sus países en la etapa posterior del torneo.

La solución esperada implica el desarrollo de una plataforma web robusta y fácil de usar que facilite la exhibición de videos de carreras de drones FPV por parte de los pilotos aficionados, permita la votación pública por parte de los espectadores y seleccione a los mejores pilotos para competir en el FPV Enthusiast Tour - IDRL. Esto no solo fomentará la participación y el compromiso dentro de la comunidad FPV en América Latina, sino que también posicionará a IDRL como un líder en la escena internacional de carreras de drones FPV.

## 3. Requerimientos

Como se mencionó previamente, se requiere implementar el backend REST de la aplicación web para habilitar a los usuarios interesados en explorar la plataforma. Por lo tanto, se definen las siguientes actividades:

* Desarrollar y exponer un servicio REST (POST) para crear una cuenta de usuario en la aplicación. En tal registro se solicitan los campos: usuario, correo electrónico y contraseña. El correo electrónico debe ser único en la plataforma dado que este se emplea para la autenticación de los usuarios en la aplicación.

* Desarrollar y exponer un servicio REST (POST) para iniciar sesión en la aplicación web, en el que se provee el correo electrónico/usuario y la contraseña con la que creó la cuenta en la aplicación. La aplicación retorna un token de sesión si el individuo se autenticó de forma correcta, de lo contrario arroja un error de autenticación y no admite el acceso a los recursos.

* Desarrollar y exponer un servicio REST (GET) para listar todas las tareas de edición que pertenecen a un usuario. El servicio entrega el identificador de la tarea y el nombre del archivo original, señalando si ya se encuentra procesado o no. El usuario debe suministrar el token de autenticación para realizar dicha operación.

* Desarrollar y exponer un servicio REST (POST) para subir y editar un vídeo. El usuario debe proveer el archivo que desea publicar y el token de autenticación para efectuar dicha operación. 
El contenido será almacenado en la plataforma y en la base datos, donde se guardará la marca de tiempo que indique cuándo se cargó y el estado del proceso de edición (uploaded o processed).

* Desarrollar y exponer un servicio REST (GET) para obtener la información de una tarea de edición específica. El usuario debe proveer el token de autenticación para realizar dicha operación. Además, el servicio REST (GET) debe permitir recuperar/descargar el video procesado de un usuario, suministrando una URL para el archivo consultado. En caso de que el vídeo no se encuentre editado, no contará con una URL asociada.

* Desarrollar y exponer un servicio REST (DELETE) para borrar el video original y el video editado de un usuario, si y sólo si el estado del proceso indica que se halla disponible. El usuario debe proveer el identificador de la tarea y el token de autenticación para llevar a cabo dicha operación.

* Despliegue de la aplicación instancias de GCP en la nube.

* Colecciones, documentación y escenarios de pruebas en Postman.

## 4. Estrategia de arquitectura

* **Vista de contexto**

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/342918a1-d4c9-43cd-9c54-686efd85b186)

* **Vista funcional**

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/42e33aa4-1bad-4479-bdac-9730628e8948)

* **Vista de informacion**

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/e2cd44c6-f770-4995-ae0c-78ba7e0ae1a9)

* **Vista de despliegue**

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/fb2a6676-ee19-447d-a714-67b1c1a41bcd)


## 5. Control de cambios

| ID | Tipo | Cambio | Impacto | Decisión |
|---|-------|--------|---------|----------|
| **C1** | Tecnología | Implementación de servicios REST. | Requiere ajustes en la estructura de la API y en las rutas de la aplicación web. | Utilizar un framework como Flask desarrollar la API REST. |
| **C2** | Tecnología | Implementación de servicios REST en la nube. | Despliegue de la aplicación en la nube servicio de GCP. | Alogar la API REST en servicio de CGP en la nube. |
| **C3** | Tecnología | Adopción de escalabilidad en la capa web. | Aplicación de escalabilidad en la capa web. | Crear los componentes necesarion para la escalabilidad progresiva y bajo demanda en la capa web. |
| **C4** | Tecnología | Adopción de escalabilidad en la capa worker tednologia Pub/Sub. | Aplicación de escalabilidad en la capa worker tednologia Pub/Sub. | Crear los componentes necesarion para la escalabilidad progresiva y bajo demanda en la capa worker. |
| **C5** | Tecnología | Cambio capa web y workers a implementación dokerizada. | Capada web y workers. | Dokerizar capa web y workers. |