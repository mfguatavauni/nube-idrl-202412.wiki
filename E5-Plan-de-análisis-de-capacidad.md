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

### Para responder a las preguntas:

**Entorno de Prueba:**

* El entorno de pruebas estará configurado de manera similar al entorno de producción, utilizando servidores virtuales y herramientas de virtualización para simular la infraestructura real, en este caso concreto dado que se van a realizar pruebas locales usaremos Docker como tecnología para la realización de estas.

El entorno de pruebas será en una maquina local con las siguientes configuraciones:

- Memoria: 16 GB
- CPU: 2,6 GHz Intel Core i7 de seis núcleos
- OS: MacOs 13.5.2 (22G91)
- Red: Dado que se virtualizará todo en una VM está no tendrá necesidad de acceso a internet, se considera despreciable el uso de la red, a nivel de uso y latencia.

Ademas los recursos computaciones dedicados exclusivamente a la aplicación bajo pruebas serán:

* Memoria: 8GB
* CPUs: 4
* Arquitectura: x86_64


**Criterios de Aceptación:**

Para todas las pruebas a realizar durante la primera iteración, se estableceran los siguientes SLA:

   | SLA  | Valor|
   | ------------- | ------------- |
   | Tiempo disponible  | > 99% |
   | Tiempo de respuesta promedio  | < 300 ms  |
   | tasa de errores (5xx)  | < 3%  |
   | Uso de cpu promedio  | < 90%  |
   | Uso de memoria promedio  | < 90%  |

### Escenarios de Prueba:

* Se identificarán y documentarán escenarios clave de uso de la aplicación, incluyendo la subida de videos, la votación de usuarios y la gestión de perfiles de usuario.

* Se desarrollarán casos de prueba detallados para cada escenario, cubriendo todas las posibles interacciones y situaciones de uso.

## Escenario 1
**Definición del escenerario de prueba:**
Se realiza la prueba de carga, con la configuracion del ambiente de la siguiente manera para CloudRun para la capa Web y Worker, base de datos Mysql y Storage en Cloud Storage, con el objetivo de validar el comportamiento de la nueva configuración.

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142179438/a63ebf17-8cce-4529-957d-b58f0153c991)

**Parámetros de Configuración:**
* Target courrency: 30
* Ramp Up time: 10
* Ramp Up steps: 10
* Hold target: 5

**Análisis de resultados:**
** Web Server: 
* Se mantiene estable de a acuerdo al aumento de la carga.
* Uso de memoria 23% promedio.
* Capacidad de procedamento 0.25 solicitudes por segundo. 
** Worker:
* Consistente procesando los topicos durante la prueba.
** Base de datos:
* Se mantiene en promedio de uso de CPU 5% durante toda la prueba.

** JMEter
* La gran mayoría de las solicitudes son exitosas.
* La estrategia de pub/sub permite atender consistentemente las nuevas solicitudes.
* Sube la latencia a medida que se atienden más solicitudes.
* La cpu aumenta consistentemente con el numero de solicitudes, mientras que la base de datos se mantiene, tambien la memoria.

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142179438/6c8cc284-38d0-49af-8369-9da70f680414)






## Escenario 2

Definición del escenario de prueba:

En este escenario, se lleva a cabo una prueba de estrés para evaluar la capacidad de respuesta de la arquitectura implementada en Google Cloud Platform (GCP). Se simula una carga de trabajo intensiva con un número específico de usuarios, con el objetivo de analizar los tiempos de respuesta del sistema bajo condiciones de alta demanda.

Métricas a Revisar:

Durante la prueba, se monitorean los siguientes aspectos:

Tiempo de respuesta: Se evalúa el tiempo que tarda el sistema en responder a las solicitudes de los usuarios bajo carga de estrés.
Elementos procesados: Se registra la cantidad de elementos (en este caso, mensajes) procesados por el sistema durante la prueba.
Comportamiento de las instancias: Se analiza cómo las instancias de GCP se comportan frente a la carga de trabajo, especialmente en términos de escalabilidad y rendimiento.
Datos de Pruebas:

La prueba se lleva a cabo con un total de 100 usuarios concurrentes, utilizando JMeter como herramienta de prueba de carga. Cada usuario se incorpora gradualmente durante un periodo de rampa de 60 segundos, y se realiza una única iteración de la prueba.

Análisis de resultados:

Durante la prueba de estrés, se observa que el sistema responde de manera adecuada a la carga generada, cumpliendo con las expectativas establecidas para los escenarios de autoescalado.

Se detectan algunos mensajes sin confirmar a medida que avanza la prueba, lo cual es esperado debido a la naturaleza del procesamiento de mensajes en cola. Se anticipa que este fenómeno disminuirá a medida que se procesen los mensajes en la cola, incluso después de finalizar la prueba.

Se registra un leve aumento en el consumo de CPU durante las pruebas, principalmente en la capa de trabajo. Sin embargo, este aumento se encuentra dentro de los límites esperados y no afecta significativamente el rendimiento del sistema debido a la efectividad de las políticas de autoescalado implementadas.

El tiempo y la capacidad de procesamiento de archivos por parte de la capa de trabajo se mantienen dentro de los parámetros esperados para la arquitectura establecida. Se observa que los videos de tamaño medio, aproximadamente 2.8 MB, se procesan en un tiempo promedio de 1 segundo, con la capacidad de procesar entre 2 y 3 videos simultáneamente según la solución implementada.

Este análisis de resultados proporciona una evaluación satisfactoria del rendimiento y la capacidad de respuesta del sistema bajo condiciones de estrés, validando la eficacia de la arquitectura implementada en GCP. Los hallazgos obtenidos servirán como base para posibles ajustes y optimizaciones futuras, con el objetivo de garantizar un servicio continuo y confiable para los usuarios.

Evidencias:

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/192fd839-5ea9-4153-9f52-558d4ff10634)

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/9c9ad062-41fc-416f-a8b4-dbd222e54d42)

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/4e5d7da3-df4d-4671-9bab-c4c7471ebf45)

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/c34ae910-f0f4-467e-926c-3000bd635348)



### Herramienta para Pruebas de Carga:

* Se empleará JMeter para las pruebas de carga, utilizando sus capacidades de scripting y análisis de resultados para evaluar el rendimiento del sistema.

* La infraestructura de pruebas se dimensionará en función de los requisitos de JMeter y el plan de pruebas establecido, asegurando que haya suficientes recursos disponibles para simular la carga esperada.
