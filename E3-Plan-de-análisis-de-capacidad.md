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
**Definición del escenario de prueba:**
Este escenario buscaba tener una aproximación a lo que la infraestructura actual en GCP puede procesar en condiciones normales 80% de CPU, supervisando la escalabilidad sobre un escesario incremental de solicitudes.

**Métricas a Revisar:**
Respuesta consistente por carga de solicitudes Vs CPS
Escalamiento por uso de CPU 
Cantidad de usuarios concurrentes


**Parámetros de Configuración:**
Para la prueba, se utilizarán los siguientes parámetros de configuración en JMeter:

Number of threads: 100
Ramp-up period (Second): 60
Loop: 1

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142179438/734251a0-e5bc-4b43-9dac-bd4ba109e82d)


**Análisis de resultados:**
Se identitica que a medida que la carga aumenta efectivamente GCP sube la cantidad instancias requeridas para procesar las solicitudes
* El sistema es consitente a los tiempos de procesamiento y respuesta solicitudes.
* Aumento de usuarios cargando solicitudes aumenta a una segunda instancia, sobre uso y procesamiento consistente.

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142179438/eff2e797-9191-472c-b3fc-22a2fcd87f6e)
![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142179438/bea3b706-e0bc-43b1-8c48-c58f9d350bb3)



## Escenario 2

**Definición del escenario de prueba:**

Para este escenario, se evaluará la capacidad del sistema para manejar una gran cantidad de usuarios concurrentes de forma incremental hasta degradar totalmente el sistema realizando las peticiones de subida de videos de forma simultánea. Esto permitirá determinar cómo responde el sistema bajo una carga de trabajo intensiva durante el proceso de cargue de videos de forma incremental o escalonada.

**Métricas a Revisar:**

Tiempo de respuesta
Tasa de éxito
Errores

Datos de Pruebas:

Durante la prueba, se utilizarán múltiples usuarios de prueba previamente registrados y autenticados en el sistema. Cada usuario realizará cargue de videos de forma simultánea e incremental.

**Parámetros de Configuración:**

Para la prueba, se utilizarán los siguientes parámetros de configuración en JMeter:

Target Concurrency: 30
Ramp Up Time (min): 10
Ramp-Up Steps Count: 10
Hold Target Rate Time (min): 5

Con estos parámetros, se simulará una situación en la que 3 usuarios concurrentes realizan cargue de video durante un periodo de tiempo de 1 minuto y cada minuto adicional se le sumaran 3 usuarios mas hasta degredar el sistema totalmente. Esto generará una carga significativa en el sistema, permitiendo evaluar su capacidad para manejar el cargue de videos simultáneamente en forma incremental.

**Análisis de resultados:**

* Se procesan 3 solicitudes por minuto con un incremento cada minuto de 3 solicitudes al llegar a 18 solicitudes el degrado de la aplicaicon es total, podemos decir que hasta 15 solicitudes el sistema es capaz de manejar la carga ya despues colapasa.
* El throughput de nuestra infraestructura es de 14.3 solicitudes por minuto
* El consumo de recursos esta sobre el 80% en los componentes
* El worker es el compomente con mayor consumo de recursos presentando picos de consumo.
* Con el aumento de request el response aumento.

**Evidencias**

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/9f429727-e0e4-4b62-8751-af5ba3b0a777)
![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/329f6ee4-eab6-41fb-a21a-0f948e635a19)
![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/10586b9a-62eb-477e-8270-444c4da08dcf)
![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/b5de65df-b74b-474e-a31a-f008c9cfa24f)
![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/b42b2d15-3844-47ba-84d7-cc9e2213e255)
![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/1863f855-d44b-42f2-ae3f-a48c83332f57)
![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/71977d31-cd54-46dd-9d77-3b365ff5f073)

### Herramienta para Pruebas de Carga:

* Se empleará JMeter para las pruebas de carga, utilizando sus capacidades de scripting y análisis de resultados para evaluar el rendimiento del sistema.

* La infraestructura de pruebas se dimensionará en función de los requisitos de JMeter y el plan de pruebas establecido, asegurando que haya suficientes recursos disponibles para simular la carga esperada.
