# Objetivo

### Desarrollar un Backend Robusto y Escalable:

* Construir una arquitectura de backend sólida que respalde todas las funcionalidades requeridas por la plataforma web del FPV Enthusiast Tour - IDRL.
* Garantizar la escalabilidad para manejar un gran volumen de usuarios y videos de manera eficiente.

# Funciones Clave

### Registro de Usuarios:

* Implementar un sistema de autenticación y gestión de usuarios que permita a los pilotos crear y administrar sus cuentas.
* Integrar funcionalidades para la gestión de perfiles de usuario, incluyendo la posibilidad de editar la información personal y restablecer contraseñas.

### Gestión de Videos:

* Desarrollar endpoints para la subida, almacenamiento y recuperación de videos de carreras de drones FPV.
* Implementar lógica para garantizar la validez y uniformidad de los videos, incluyendo la verificación de formatos y la imposición de límites de duración.

### Sistema de Votación:

* Crear endpoints para permitir a los usuarios votar por los videos que prefieran.
* Diseñar algoritmos para calcular y actualizar las clasificaciones de los videos en función de los votos recibidos.

### Integración con la Base de Datos:

* Seleccionar y configurar una base de datos adecuada para almacenar la información de usuarios, videos y votos.
* Implementar modelos de datos eficientes y relaciones entre entidades para garantizar un acceso rápido y seguro a los datos.

### Gestión de Seguridad:

* Establecer medidas de seguridad robustas para proteger la plataforma contra ataques y accesos no autorizados.
* Implementar autenticación y autorización adecuadas para garantizar que solo los usuarios registrados puedan subir videos y votar.

### Escalabilidad y Rendimiento:

* Diseñar la arquitectura del backend con enfoque en la escalabilidad horizontal para manejar picos de carga y futuras expansiones.
* Optimizar consultas y operaciones de base de datos para garantizar un rendimiento óptimo incluso en condiciones de alta demanda.

# Descripción

El Documento de Arquitectura del Proyecto "Plataforma Web FPV Enthusiast Tour - IDRL" es un recurso fundamental para guiar el desarrollo de la aplicación dedicada a la promoción y gestión de carreras de drones FPV a nivel internacional. Este documento proporciona una visión detallada sobre la estructura, componentes y funcionalidades del sistema, así como su alineación con los objetivos y requisitos del proyecto.

El objetivo principal de este documento es definir la arquitectura técnica necesaria para la implementación eficiente de la plataforma web del FPV Enthusiast Tour - IDRL. Se centrará en el desarrollo del backend de la plataforma, abordando aspectos clave como el registro de usuarios, la gestión de videos, el sistema de votación, la integración con la base de datos, la seguridad y el rendimiento.

Además de proporcionar una descripción detallada de la arquitectura propuesta, incluyendo los componentes del sistema y la infraestructura tecnológica necesaria, este documento también servirá como una herramienta de comunicación y referencia para todos los miembros del equipo de desarrollo. Facilitará una comprensión común de la arquitectura del sistema y promoverá la colaboración efectiva durante todas las etapas del desarrollo.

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

## 2. Contexto del problema

El proyecto "Plataforma Web FPV Enthusiast Tour - IDRL" se sitúa en el ámbito de la promoción y gestión de carreras de drones FPV a nivel internacional. Este sector ha experimentado un crecimiento significativo en los últimos años debido al aumento de interés en el deporte y la tecnología FPV, así como a la expansión de comunidades dedicadas a estas actividades.

La problemática principal radica en la necesidad de proporcionar una plataforma centralizada y eficiente para la participación de pilotos aficionados de drones FPV en el FPV Enthusiast Tour - IDRL. Actualmente, no existe una solución integral que permita a los pilotos exhibir sus videos de carreras, a los espectadores votar por sus favoritos, y a la IDRL seleccionar a los mejores pilotos para representar a sus países en la etapa posterior del torneo.

La solución esperada implica el desarrollo de una plataforma web robusta y fácil de usar que facilite la exhibición de videos de carreras de drones FPV por parte de los pilotos aficionados, permita la votación pública por parte de los espectadores y seleccione a los mejores pilotos para competir en el FPV Enthusiast Tour - IDRL. Esto no solo fomentará la participación y el compromiso dentro de la comunidad FPV en América Latina, sino que también posicionará a IDRL como un líder en la escena internacional de carreras de drones FPV.

## 3. Requerimientos

Como se mencionó previamente, se requiere implementar el backend REST de la aplicación web para habilitar a los usuarios interesados en explorar la plataforma. Así, se definen las siguientes actividades:

* Desarrollar y exponer un servicio REST (POST) para crear una cuenta de usuario en la aplicación. En tal registro se solicitan los campos: usuario, correo electrónico y contraseña. El correo electrónico debe ser único en la plataforma dado que este se emplea para la autenticación de los usuarios en la aplicación.

* Desarrollar y exponer un servicio REST (POST) para iniciar sesión en la aplicación web, en el que se provee el correo electrónico/usuario y la contraseña con la que creó la cuenta en la aplicación. La aplicación retorna un token de sesión si el individuo se autenticó de forma correcta, de lo contrario arroja un error de autenticación y no admite el acceso a los recursos.

* Desarrollar y exponer un servicio REST (GET) para listar todas las tareas de edición que pertenecen a un usuario. El servicio entrega el identificador de la tarea y el nombre del archivo original, señalando si ya se encuentra procesado o no. El usuario debe suministrar el token de autenticación para realizar dicha operación.

* Desarrollar y exponer un servicio REST (POST) para subir y editar un vídeo. El usuario debe proveer el archivo que desea publicar y el token de autenticación para efectuar dicha operación. 
El contenido será almacenado en la plataforma y en la base datos, donde se guardará la marca de tiempo que indique cuándo se cargó y el estado del proceso de edición (uploaded o processed).

* Desarrollar y exponer un servicio REST (GET) para obtener la información de una tarea de edición específica. El usuario debe proveer el token de autenticación para realizar dicha operación. Además, el servicio REST (GET) debe permitir recuperar/descargar el video procesado de un usuario, suministrando una URL para el archivo consultado. En caso de que el vídeo no se encuentre editado, no contará con una URL asociada.

* Desarrollar y exponer un servicio REST (DELETE) para borrar el video original y el video editado de un usuario, si y sólo si el estado del proceso indica que se halla disponible. El usuario debe proveer el identificador de la tarea y el token de autenticación para llevar a cabo dicha operación.

* Despliegue de la aplicación (Docker o Máquina Virtual).

* Colecciones, documentación y escenarios de pruebas en Postman.

## 4. Estrategia de arquitectura

* **Vista de contexto**

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/14cb8490-a159-4b6f-88ce-1670c69dc341)

* **Vista funcional**

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/42e33aa4-1bad-4479-bdac-9730628e8948)

* **Vista de informacion**

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/e2cd44c6-f770-4995-ae0c-78ba7e0ae1a9)


* **Vista de despliegue**

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/c81c2af0-2a70-4b2e-a9e1-8c700879f130)

## 5. Control de cambios

| ID | Tipo | Cambio | Impacto | Decisión |
|---|-------|--------|---------|----------|
| **C1** | Tecnología | Implementación de servicios REST para la interacción con aplicaciones móviles. | Requiere ajustes en la estructura de la API y en las rutas de la aplicación web. | Utilizar un framework como Flask desarrollar la API REST. |



