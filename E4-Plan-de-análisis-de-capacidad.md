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
Se realiza una prueba de estres con un numero de usuarios, con esto podemos determinar los tiempos de respuesta de la arquitectura realizada en GCP, inicialmente el entorno tiene 3 instancias por defecto con reglas autoescalado por consumo de CPU para la capa web y worker.

**Métricas a Revisar:**

Tiempo de respuesta
Elementos procesados
Comportamiento de las instancias

Datos de Pruebas:

Durante la prueba, se revisa la capacidad de respuesta de las instancias de GCP para responder a la demanda planteada en la prueba.

**Parámetros de Configuración:**

Para la prueba, se utilizarán los siguientes parámetros de configuración en JMeter:

Number concurrency (users): 100
Ramp Up periodo (seconds): 60
Loop: 1

**Análisis de resultados:**

* El aplicativo responde adecuadamente a la carga de estres con el planteamiento de escalamientos planteado.

* Nos encontramos con mensajes sin confirmar a medida que las pruebas avanzan, pero se espera que disminuyan a medida que se procesan mensajes ya que aunque la prueba termina el worker continua procesando los mensajes en cola.

* Solamente se identifica una leve aumento de consumo de CPU durante las pruebas ya que la capa Worker sigue procesando adecuadamente de acuerdo a la politica de escalamiento para esta capa.

* El tiempo y capacidad del worker para procesar archivos es adecuada al comportamiento esperado para la arquitectura planteada. Video de 2.8 Mb se procesa en aproximadamento 1 seg procesando entre 2 y 3 videos simultaneamente por la solución.


![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142179438/0fbaaf5d-ee17-4cc1-9a9c-ce52a18bf785)
![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142179438/ed9b847a-2b7d-43b5-b059-e7da0891d01c)
![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142179438/da16e5ae-58cb-453e-94d2-8e2e5c05075e)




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

* Durante el análisis de los resultados obtenidos, se pudo observar un patrón consistente en el procesamiento de solicitudes, con una tasa inicial de 3 solicitudes por minuto y un aumento gradual de 3 solicitudes por minuto hasta alcanzar una carga máxima de 30 usuarios concurrentes. Este comportamiento contrasta positivamente con experiencias anteriores, donde la aplicación presentaba fallos y dejaba de responder en momentos de alta demanda. En este ejercicio, la aplicación demostró una mayor robustez y capacidad para adaptarse a las necesidades de los usuarios, asegurando un servicio continuo y confiable.

* El rendimiento de la infraestructura también fue motivo de satisfacción, con un throughput de 3.3 solicitudes por minuto. Este valor, aunque menor en comparación con el throughput anterior de 33 solicitudes por minuto, representa una mejora significativa en términos de estabilidad y capacidad de respuesta del sistema. Se evidencia así un esfuerzo por parte del equipo en optimizar el rendimiento de la infraestructura, lo cual se tradujo en una experiencia de usuario más satisfactoria.

* En lo que respecta al consumo de recursos en Google Cloud Platform (GCP) por parte de cada componente, se destacan dos hallazgos importantes. En primer lugar, la capa web mantuvo un nivel de consumo constante de aproximadamente el 20%, lo cual indica una eficiente gestión de recursos y una capacidad adecuada para manejar la carga de trabajo. Esta estabilidad en el consumo permitió evitar la necesidad de escalar la capa web, lo que contribuyó a mantener un equilibrio en el uso de recursos y a optimizar los costos asociados.

* Por otro lado, la capa worker experimentó una mejora notable en su rendimiento, aunque alcanzó su capacidad máxima después de los 15 usuarios concurrentes. Esto se tradujo en un aumento de la latencia en el procesamiento de las solicitudes, pero cabe destacar que el servicio Pub/Sub continuó funcionando de manera ininterrumpida. Ante esta situación, el sistema respondió de manera proactiva, escalando automáticamente a las 3 instancias previamente definidas para la capa worker. Esta capacidad de autoescalado garantizó la disponibilidad y la capacidad de respuesta del sistema, incluso en momentos de alta demanda.

* Otro aspecto relevante a destacar es la reducción del porcentaje de error, que pasó de un 3% a un 0.56%. Esta disminución significativa refleja una mejora sustancial en la estabilidad y la calidad del sistema, lo cual se traduce directamente en una experiencia de usuario más fluida y libre de interrupciones.

* El análisis de resultados revela una evolución positiva en el desempeño y la capacidad de respuesta del sistema. A través de mejoras en la infraestructura, una gestión eficiente de recursos y la implementación de estrategias de escalabilidad, se logró garantizar un servicio continuo y confiable para los usuarios, incluso en situaciones de alta demanda. Estos hallazgos proporcionan una base sólida para futuras optimizaciones y mejoras, con el objetivo de seguir ofreciendo una experiencia de usuario excepcional y mantener la competitividad en el mercado.

**Evidencias**

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/64a59182-cd28-43bd-b798-74cda0ff3e86)

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/fdd55942-6b44-49af-bd90-8ec0b042d17f)

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/a2564ac4-f2c2-4fb1-9451-7845af572b83)

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/13f3591e-4d3c-4396-b917-2c7fc4cc7b5c)

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/5389d897-aa19-4f87-b517-db6d71e667a4)

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/6eb13319-c318-4007-96c6-859b9db93761)

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/fdaa175c-6dab-4b7e-b785-8e2fca2bdf4a)

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/ccc7f997-5590-44e0-bde0-4b5d6d924d0e)

![image](https://github.com/mfguatavauni/nube-idrl-202412/assets/142058726/1ec0754f-e7e1-4be0-9ac0-acab23a5460e)

### Herramienta para Pruebas de Carga:

* Se empleará JMeter para las pruebas de carga, utilizando sus capacidades de scripting y análisis de resultados para evaluar el rendimiento del sistema.

* La infraestructura de pruebas se dimensionará en función de los requisitos de JMeter y el plan de pruebas establecido, asegurando que haya suficientes recursos disponibles para simular la carga esperada.
