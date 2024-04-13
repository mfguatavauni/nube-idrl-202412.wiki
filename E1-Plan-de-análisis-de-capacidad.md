# Estrategia de pruebas

## 1.	Aplicación Bajo Pruebas

### 1.1. Nombre Aplicación: 

Plataforma Web FPV Enthusiast Tour - IDRL

### 1.2. Versión: 

1.0

### 1.3. Descripción:

La aplicación "Plataforma Web FPV Enthusiast Tour - IDRL" es una plataforma web diseñada para facilitar la participación de pilotos aficionados de drones FPV en el FPV Enthusiast Tour - IDRL. Permite a los pilotos subir sus videos de carreras de drones FPV, a los espectadores votar por sus favoritos, y a la IDRL seleccionar a los mejores pilotos para representar a sus países en la etapa posterior del torneo.

### 1.4. Funcionalidades Core:

* Registro de usuarios
* Subida de videos de carreras de drones FPV
* Sistema de votación pública
* Selección de los mejores pilotos basada en votos del público

### 1.5. Diagrama de Arquitectura:

### 1.6. Diagrama de Contexto:

### 1.7. Modelo de Datos:

### 1.8. Modelo de GUI:

## 2. Contexto de la estrategia de pruebas

### 2.1. Objetivos:

* Establecer cuáles son los objetivos que se esperan alcanzar durante el periodo de pruebas, abarcando tanto los aspectos funcionales como no funcionales de la aplicación.

* Enfoque en la detección temprana de defectos y problemas de rendimiento, asegurando la calidad y estabilidad del sistema.

* Lograr una cobertura exhaustiva de las funcionalidades principales de la plataforma web FPV Enthusiast Tour - IDRL, incluyendo la subida de videos, el sistema de votación y la gestión de usuarios.

* Garantizar que la aplicación cumpla con los estándares de calidad y rendimiento establecidos por la IDRL.

### 2.2. Duración de la iteración de pruebas:

* El periodo de pruebas se extenderá durante 6 semanas, comenzando el 15/04/2024 y finalizando el 26/05/2024.

### 2.3. Presupuesto de pruebas:

### 2.3.1. Recursos Humanos:

* El equipo de pruebas estará conformado por:

| Nombre                          | Correo                       |
|---------------------------------|------------------------------|
| Sandra Guevara   | sm.guevaram1@uniandes.edu.co     |
| Miguel Fair Guatava Castiblanco | mf.guatava47@uniandes.edu.co |
| John Alexander Pardo Gonzalez   | j.pardog@uniandes.edu.co     |
| Angel Racini Meza | a.racini@uniandes.edu.co |


* Cada miembro del equipo de pruebas dedicará de 4 a 6 horas por semana para la ejecución de pruebas, con un total de 32 a 48 horas de trabajo dedicadas al periodo de pruebas.

### 2.3.2. Recursos Computacionales:

* Se utilizarán instancias de máquinas virtuales en Google Cloud Platform (GCP) para alojar el backend de la aplicación. Estas instancias serán configuradas de manera similar a los servidores de producción para garantizar resultados realistas durante las pruebas de carga y rendimiento.

* Las pruebas se realizarán desde computadoras locales ubicadas en las instalaciones del equipo de desarrollo. Estas computadoras estarán configuradas con las herramientas necesarias para ejecutar pruebas de interfaz de usuario y compatibilidad.

Para las pruebas locales se aprovisionará una maquina virtual que esté acorde a las necesidades y que sea igual que un servidor de producción, esta maquina virtual tendrá las siguientes caracteristicas:

  * **Memoria**: 8GB
  * **CPU**: 4
  * **Arquitectura**: x86_64


### 2.4. TNT (Técnicas, Niveles y Tipos) de pruebas:

* Se emplearán diversas técnicas de pruebas, incluyendo pruebas funcionales, pruebas de carga y rendimiento.

* Los niveles de pruebas abarcarán desde pruebas unitarias y de integración hasta pruebas de sistema.

* Los tipos de pruebas incluirán pruebas manuales y pruebas automatizadas, utilizando herramientas como JMeter.

### 2.5. Distribución de Esfuerzo:

* Se planificará realizar pruebas continuas a lo largo del ciclo de desarrollo, integrando las pruebas en cada etapa del proceso de desarrollo de software.

* Se asignará tiempo y recursos adicionales para la ejecución de pruebas de carga y rendimiento en etapas clave del desarrollo, como la implementación de nuevas funcionalidades o la preparación para el lanzamiento.

* Para responder a las preguntas:

**Entorno de Prueba:**

El entorno de pruebas estará configurado de manera similar al entorno de producción, utilizando servidores virtuales y herramientas de virtualización para simular la infraestructura real. Las tecnologías que se van a usar serán:

- Postgres 13
- Redis 
- Python 3.10 usando el framework Flask
- Docker

**_Limitaciones de las herramientas:_**

- Dado que las pruebas se van  a ejecutar usando Docker en una misma VM de forma local, los contenedores van a competir por los recursos aprovisionados dentro de esta, por lo que un exceso de procesamiento en un nodo de la arquitectura puede ser un cuello de botella para el rendimiento de los otros servicios. 
- A nivel de red, no se espera un mayor overhead dado que se van a conectar en un red interna dentro de la misma VM.
- Redis ofrece un almacenamiento en memoria que permite que las peticiones se hagan dentro de la misma red con latencias menores a 1 ms
- Postgres es un motor de bases de datos bastante eficiente, sin embargo, las operaciones de escritura en DB relacionales es algo alto, además si se van a ejecutar muchas consultas en una misma petición puede ser un cuello de botella para el rendimiento general de la aplicación.
- Flask es un framework web para python, sin embargo, es ampliamente reconocido que python a nivel de rendimiento no ofrece las mejores capacidades comparado con otros lenguajes como golang, C incluso JAVA.


* Se realizarán pruebas en diferentes configuraciones de hardware y software para garantizar la compatibilidad con una amplia gama de dispositivos y sistemas operativos.

**Criterios de Aceptación:**

* Se establecerán criterios de aceptación detallados para cada aspecto de la aplicación, incluyendo tiempo de respuesta, rendimiento, seguridad y funcionalidad.

* Se definirán métricas específicas para evaluar el éxito del proyecto, incluyendo la tasa de error, la disponibilidad del sistema y la satisfacción del usuario.

| Criterio  | Valor|
| ------------- | ------------- |
| Tiempo disponible  | > 99% |
| Tiempo de respuesta  | < 150 ms  |
| tasa de errores (5xx)  | < 3%  |

**Escenarios de Prueba:**

* Se identificarán y documentarán escenarios clave de uso de la aplicación, incluyendo la subida de videos, la votación de usuarios y la gestión de perfiles de usuario.

* Se desarrollarán casos de prueba detallados para cada escenario, cubriendo todas las posibles interacciones y situaciones de uso.

**Parámetros de Configuración:**

* Se configurará un entorno de prueba dedicado, utilizando herramientas como Docker y Kubernetes para la gestión de contenedores y la escalabilidad de la infraestructura.

* Se garantizará que las herramientas de pruebas estén correctamente configuradas y optimizadas para el entorno de prueba, minimizando los tiempos de ejecución y maximizando la eficiencia de las pruebas.

**Escenarios Clave para Pruebas de Carga:**

* Escenario 1: Subida masiva de videos por parte de los pilotos, simulando un alto volumen de solicitudes de subida de videos simultáneas.


* Escenario 2: Votación simultánea de múltiples usuarios por diferentes videos, evaluando la capacidad del sistema para manejar una gran cantidad de usuarios concurrentes.

**Herramienta para Pruebas de Carga:**

* Se empleará JMeter para las pruebas de carga, utilizando sus capacidades de scripting y análisis de resultados para evaluar el rendimiento del sistema.

* La infraestructura de pruebas se dimensionará en función de los requisitos de JMeter y el plan de pruebas establecido, asegurando que haya suficientes recursos disponibles para simular la carga esperada.