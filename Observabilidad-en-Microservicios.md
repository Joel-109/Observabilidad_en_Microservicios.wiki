Observabilidad en Microservicios 

Parcial 2

Hecho por: 
* Camilo Otalora
* Julián Pedraza
* Joel Alba 


# 1. Introducción a la Observabilidad

## 1.1 ¿Qué es la observabilidad y por qué es clave en sistemas distribuidos? 

La observabilidad se define, según IBM, como la capacidad de comprender el estado interno de un sistema complejo basándose únicamente en el conocimiento de sus salidas externas, es decir, en su telemetría [1]

Este concepto proviene de la teoría de control en ingeniería y ha sido adaptado al mundo tecnológico para garantizar la disponibilidad, el rendimiento y la seguridad de sistemas modernos en la nube.

En esencia, la observabilidad es la capacidad de un sistema de exponer suficiente información interna para que los equipos puedan:

* Conocer su estado, rendimiento y comportamiento en tiempo real.

* Detectar y resolver problemas de manera proactiva.

* Tomar decisiones informadas sobre estabilidad y escalabilidad.

Su eficacia se basa en tres pilares fundamentales de la observabilidad:
* Registros (Logs)
Son registros detallados e inmutables de cada evento que ocurre en el sistema. Se utilizan principalmente para depurar y solucionar problemas específicos.
* Rastreos (Traces)
Capturan el recorrido de principio a fin de cada solicitud a través de distintos componentes, permitiendo identificar cuellos de botella en la comunicación entre servicios.

* Métricas (Metrics)
Son medidas numéricas del rendimiento del sistema en el tiempo (ej. CPU, memoria, latencia). Sirven para supervisar la salud general y detectar anomalías.

[1]

## 1.2 ¿Cómo funcionan las herramientas de observabilidad?

Las herramientas de observabilidad generalmente automatizan tres procesos clave para ayudar a las compañías a comprender sus pilas tecnológicas con mayor claridad:

**Recopilación de Datos<br>**

Es la base de la observabilidad. Las herramientas recopilan, agregan y centralizan de forma continua toda la telemetría del sistema (métricas, registros y rastreos), incluyendo datos de CPU, memoria, latencia, disponibilidad, etc.

**Monitorización<br>**
Transforman los datos recopilados en visualizaciones accionables mediante paneles de control. Estos permiten supervisar el estado de aplicaciones, servicios y objetivos empresariales en tiempo real, utilizando herramientas como mapas de dependencias para entender las relaciones entre componentes.

**Análisis<br>**
Correlacionan y examinan los datos de múltiples fuentes para proporcionar insights prácticos. A diferencia de las herramientas tradicionales (APM), el software de observabilidad moderno se centra en métricas de nivel de servicio (SLI/SLO) y utiliza inteligencia artificial para destacar la información relevante, separando las señales importantes del "ruido".

[1]
## 1.3 ¿Por qué es clave en sistemas distribuidos?

Los sistemas distribuidos están formados por múltiples nodos o dispositivos interconectados que cooperan para realizar tareas complejas. Gracias a esta colaboración, ofrecen escalabilidad, tolerancia a fallos y alto rendimiento, lo que los hace fundamentales en aplicaciones como el comercio electrónico, el renderizado de video y la computación científica. [2]

Dentro de este panorama, las arquitecturas basadas en microservicios se han vuelto especialmente comunes. Sin embargo, su naturaleza distribuida también las hace más difíciles de gestionar y diagnosticar. Aquí es donde la observabilidad se convierte en un componente esencial, ya que permite comprender y controlar entornos complejos a través de datos de telemetría. [2]

A continuación, se destacan los principales retos de los sistemas distribuidos y cómo la observabilidad ayuda a enfrentarlos:

**Múltiples componentes independientes**

* Cada microservicio funciona de manera autónoma, pero colabora con otros. Esto dificulta entender el sistema en conjunto.

* La observabilidad permite tener una visión unificada del estado de toda la arquitectura.

**Comunicación en red**

* Las fallas no siempre se deben al código: pueden ser por latencia en la red, errores en APIs o pérdida de mensajes.

* Con trazabilidad (traces), se puede seguir el recorrido de cada petición y localizar dónde se produce la degradación.

**Escalabilidad y elasticidad**

* Los sistemas distribuidos escalan dinámicamente (contenedores que suben o bajan según demanda).

* La observabilidad asegura que este escalamiento no afecte la disponibilidad ni los acuerdos de nivel de servicio (SLA/SLO).

**Alta variabilidad de fallos**

* Un error puede provenir de un solo microservicio y propagarse.

* Con observabilidad, los equipos detectan fallos ocultos antes de que impacten a los usuarios finales.

**Entornos dinámicos en la nube**

* En Kubernetes, Docker o servicios serverless, los contenedores aparecen y desaparecen constantemente.

* Sin observabilidad, resulta casi imposible diagnosticar problemas en tiempo real.

## 1.4 Conceptos importantes resiliencia, disponibilidad y observabilidad

En arquitecturas basadas en microservicios, los conceptos de resiliencia, disponibilidad y observabilidad están profundamente interconectados. Cada uno cumple un rol diferente, pero en conjunto aseguran que los sistemas distribuidos funcionen de manera confiable:

* La disponibilidad es la capacidad de que un servicio esté siempre operativo y accesible para los usuarios. En arquitecturas de microservicios, mantener una alta disponibilidad —por ejemplo, un 99.9% en un sistema de pagos en línea— es fundamental para garantizar la continuidad del negocio. Sin embargo, lograrlo requiere de observabilidad, ya que sin métricas, logs y trazas es imposible medir en tiempo real si el sistema cumple con los acuerdos de nivel de servicio (SLA/SLO).


* La resiliencia se refiere a la habilidad de un sistema para resistir fallos y recuperarse rápidamente sin afectar la experiencia del usuario. En un entorno distribuido, si un microservicio como el de inventario falla, otros componentes deben seguir funcionando mediante mecanismos como reintentos, balanceo de carga o circuit breakers. Para que estas estrategias funcionen correctamente, la resiliencia depende de la observabilidad, que permite detectar el punto exacto de la falla y activar la respuesta adecuada.

* La observabilidad actúa como el sistema nervioso central que conecta disponibilidad y resiliencia. Gracias a ella, los equipos pueden descubrir degradaciones, identificar la raíz de los problemas y validar si las estrategias de recuperación son efectivas. Por ejemplo, mediante tracing es posible saber si un error en la base de datos está afectando a la API de usuarios o si un aumento de latencia se debe a un problema en la red.

# 2. Principios Fundamentales de Observabilidad  

## 2.1. Las tres señales principales: métricas, logs y trazas  

La observabilidad moderna se fundamenta en tres tipos de señales o pilares que, combinados, permiten entender de forma integral el comportamiento de un sistema distribuido:  

1. **Monitoreo (Métricas)**  
   - Representan información agregada del sistema, como contadores o histogramas en un rango temporal.  
   - **Ejemplo:** número de peticiones procesadas en un minuto, porcentaje de errores en un servicio.  
   - **Valor:** muestran *qué ocurrió* y *cuándo ocurrió*.  
   - **Limitación:** no explican en detalle el *por qué* de los problemas.  

2. **Logging (Registros)**  
   - Capturan eventos discretos con un contexto enriquecido (ej. parámetros, IDs, timestamps).  
   - **Ejemplo:** “Error 401: usuario no autorizado en el servicio de autenticación a las 14:23:11”.  
   - **Valor:** permiten entender condiciones específicas y depurar errores.  
   - **Limitación:** generan grandes volúmenes de datos y requieren políticas claras para evitar ruido.  

3. **Trazabilidad (Tracing)**  
   - Se centra en el ciclo de vida de una request a través de múltiples microservicios.  
   - Divide el recorrido en **spans**, que representan cada salto entre componentes.  
   - **Ejemplo:** seguimiento de una compra en línea → carrito → pago → inventario → envío.  
   - **Valor:** detecta cuellos de botella y mide tiempos exactos de cada paso.  
   - **Limitación:** exige instrumentación del sistema, lo que puede aumentar la complejidad.  

[3]

---

###  Comparación de las tres señales principales  

| Característica   | **Métricas**                              | **Logs**                                    | **Trazas**                                      |
|------------------|-------------------------------------------|---------------------------------------------|------------------------------------------------|
| **Qué muestran** | Estado general y tendencias.              | Eventos específicos con contexto.           | Ciclo de vida de una request.                  |
| **Ejemplo**      | “2000 solicitudes/minuto, 1% errores”.    | “Error 500 en el servicio X a las 10:15:32”.| Request #123: API Gateway → Auth → DB (2.3s).  |
| **Ventaja**      | Fácil de agregar y visualizar.            | Precisión y contexto detallado.             | Identificación de cuellos de botella.          |
| **Limitación**   | No explica causas profundas.              | Gran volumen de datos.                      | Requiere instrumentación adicional.            |

---

## 2.2. Indicadores clave: latencia, tráfico, errores y saturación (método RED)  

El **método RED** es una práctica recomendada para supervisar microservicios y se basa en medir cuatro indicadores fundamentales:  

1. **Latencia** : tiempo de respuesta de una petición.  
2. **Tráfico** : cantidad de peticiones procesadas en un periodo de tiempo.  
3. **Errores** : tasa de fallos o respuestas incorrectas.  
4. **Saturación** : nivel de uso de los recursos del sistema frente a su capacidad.  

Estos indicadores permiten detectar anomalías de rendimiento y configurar alertas proactivas antes de que impacten a los usuarios.  

---

## 2.3. Modelos de madurez en observabilidad  

Los modelos de madurez definen qué tan avanzado está un sistema en la práctica de observabilidad.  

1. **Nivel 0 – Monitoreo básico**  
   - Solo métricas de infraestructura (CPU, RAM, disco).  

2. **Nivel 1 – Observabilidad inicial**  
   - Métricas de aplicación (tiempos de respuesta, errores).  
   - Recolección básica de logs.  

3. **Nivel 2 – Observabilidad intermedia**  
   - Implementación de trazabilidad distribuida.  
   - Correlación entre métricas, logs y trazas.  
   - Dashboards centralizados.  

4. **Nivel 3 – Observabilidad avanzada**  
   - Integración con SLI/SLO.  
   - Uso de IA para correlación y priorización de incidentes.  
   - Validación de resiliencia mediante *chaos engineering*.  

---

### Comparación de niveles de madurez  

| **Nivel** | **Características principales**                       | **Limitaciones**                                   |
|-----------|--------------------------------------------------------|---------------------------------------------------|
| **0 – Monitoreo básico** | Métricas de infraestructura.                   | Sin visibilidad de aplicaciones.                  |
| **1 – Inicial**           | Logs + métricas de aplicación.                | Difícil correlación de datos.                     |
| **2 – Intermedio**        | Trazabilidad distribuida + dashboards.        | Mayor complejidad operativa.                      |
| **3 – Avanzado**          | SLI/SLO + IA + chaos engineering.             | Mayor costo y necesidad de cultura DevOps madura. |

---

# 3. Herramientas y Tecnologías Populares

## 3.1 Prometheus:

Prometheus es una herramienta de código abierto creada por SoundCloud y actualmente parte de la Cloud Native Computing Foundation (CNCF). Se especializa en recolectar y almacenar métricas en forma de series temporales, como el uso de CPU en un minuto o el número de peticiones por segundo, y utiliza su propio lenguaje de consultas, PromQL, que le da gran flexibilidad. Se emplea principalmente para monitorear infraestructura, servicios y aplicaciones en tiempo real, especialmente en entornos con Kubernetes y microservicios, así como para detectar patrones o anomalías a través de métricas numéricas.

**Ventajas:**

* Gratuito y de código abierto.

* Muy popular en arquitecturas cloud-native.

* Amplia integración con otras herramientas (Grafana, Alertmanager).

**Desventajas:**

* El almacenamiento de datos históricos es limitado.

* No es ideal para logs ni para trazabilidad.

* Puede requerir configuración compleja en sistemas grandes.

En lo referente al funcionamiento de Prometheus, se tienen los siguientes componentes princiapes:

**Recopilación de datos:** Un servidor Prometheus se configura para extraer periódicamente métricas de los endpoints HTTP en destinos designados, como aplicaciones o servidores.

**Base de datos de series temporales:** Las métricas numéricas recopiladas se almacenan con una marca de tiempo y un conjunto de pares clave-valor (etiquetas) que proporcionan contexto, como instance="web-server-1".

**PromQL:** El lenguaje de consulta Prometheus (PromQL) se utiliza para filtrar, agregar y analizar los datos de series temporales. 

**Visualización:** si bien Prometheus tiene una interfaz web básica, la mayoría de los usuarios la integran con Grafana, una poderosa herramienta de visualización que crea paneles a partir de las métricas recopiladas.

## 3.2 Grafana:

Grafana es una plataforma de visualización de datos que se integra con múltiples fuentes como Prometheus, MySQL, ElasticSearch o InfluxDB, y permite crear dashboards interactivos donde las métricas se muestran en gráficos, tablas o alertas visuales. Se utiliza para tener una vista centralizada y en tiempo real del estado de un sistema, mostrar información de forma clara a equipos de operaciones o gerencia, y en proyectos donde es necesario identificar patrones de manera visual.

Funcionalidades principales

* Visualización: Transforma los datos en gráficos, mapas de calor, histogramas y otras visualizaciones interactivas y personalizables para facilitar la comprensión.

* Conectividad de datos: Se conecta a una amplia gama de fuentes de datos, tanto de bases de datos de series de tiempo (como Prometheus e InfluxDB) como de bases de datos relacionales (como MySQL y PostgreSQL), servicios en la nube (como AWS CloudWatch) y más.

* Alertas: Permite configurar alertas basadas en umbrales o anomalías en los datos para notificar a los equipos a través de varios canales, como correo electrónico, Slack o PagerDuty.

* Observabilidad: Se utiliza para analizar métricas, registros (logs) y rastreos (traces), ofreciendo una visión completa del comportamiento de los sistemas.

* Análisis: Ofrece funcionalidades para explorar datos, realizar consultas ad-hoc y comparar diferentes rangos de tiempo o fuentes de datos.

* Dashboards compartibles: Los cuadros de mando se pueden compartir fácilmente con otros miembros o equipos de la organización, fomentando una cultura orientada a los datos.

**Ventajas:**

* Gratuito y de código abierto (con versión empresarial de pago).

* Compatible con una gran variedad de fuentes de datos.

* Dashboards personalizables y fáciles de compartir.

**Desventajas:**

* Depende de otras herramientas para recolectar datos (no almacena métricas por sí sola).

* Puede requerir curva de aprendizaje para configuraciones avanzadas.

## 3.3 Jaeger:

Jaeger es una herramienta de trazabilidad distribuida creada por Uber y actualmente parte de la CNCF. Permite seguir el recorrido de una petición a través de distintos microservicios, identificando dónde se producen retrasos o errores, lo que la hace especialmente útil en arquitecturas complejas donde los problemas no se detectan fácilmente con solo métricas o logs. Se utiliza para diagnosticar problemas de rendimiento en microservicios, detectar cuellos de botella en flujos de datos y en entornos que emplean Kubernetes, Istio y OpenTelemetry.

Cómo funciona Jaeger

Jaeger se basa en los conceptos de trazabilidad distribuida, que se fundamentan en dos componentes principales: 

* Spans (tramos): Una unidad lógica de trabajo que representa una operación individual (por ejemplo, una llamada HTTP o una consulta a una base de datos) dentro de una traza. Cada tramo incluye el nombre de la operación, la hora de inicio, la duración y metadatos relevantes.
* Trace (traza): Una colección de tramos que pertenecen a la misma transacción. Representa el recorrido completo de una solicitud a través de múltiples microservicios. 

El proceso de rastreo en Jaeger sigue estos pasos: 

* Instrumentación: Las aplicaciones se instrumentan con bibliotecas cliente de Jaeger (ahora sustituidas en gran medida por los SDK de OpenTelemetry) para generar datos de rastreo.
* Generación de trazas: Cuando se ejecuta la aplicación, se crea una traza con un ID único para cada solicitud. A medida que la solicitud pasa por los diferentes microservicios, se generan tramos que registran cada operación.
* Propagación de contexto: Jaeger propaga los identificadores de la traza (el ID de la traza y del tramo padre) entre servicios para conectar todos los tramos relacionados con una misma transacción.
* Recopilación y almacenamiento: Un agente de Jaeger (o un recopilador de OpenTelemetry) recibe los datos de rastreo y los envía a un componente de recopilación, que los almacena en un backend de almacenamiento persistente como Elasticsearch o Cassandra.
* Visualización: La interfaz de usuario (IU) de Jaeger permite a los desarrolladores buscar, filtrar y visualizar las trazas para analizar el comportamiento del sistema. 

**Ventajas:**

* Gratuito y de código abierto.

* Excelente para sistemas distribuidos con múltiples microservicios.

* Se integra con Prometheus, Grafana y OpenTelemetry.

**Desventajas:**

* No maneja métricas ni logs (solo trazabilidad).

* Requiere instrumentar las aplicaciones, lo que puede aumentar complejidad.

## 3.4 Alternativas y complementos
Además de Prometheus, Grafana y Jaeger, existen otras herramientas muy usadas que complementan la observabilidad:

**ELK Stack (Elasticsearch, Logstash, Kibana)**

El ELK Stack es un conjunto de herramientas de código abierto diseñado principalmente para la gestión y análisis de logs. Elasticsearch se encarga del almacenamiento y búsqueda de datos, Logstash procesa y transforma los registros, mientras que Kibana ofrece visualización interactiva. Es muy útil en sistemas donde los logs son la principal fuente de observabilidad, especialmente en aplicaciones distribuidas que generan grandes volúmenes de datos. ELK es gratuito en su versión básica, aunque existen distribuciones comerciales como Elastic Cloud con funciones adicionales.

* Ventajas: potente capacidad de búsqueda en tiempo real, ecosistema maduro y flexible, gran comunidad de soporte.

* Desventajas: puede ser costoso de operar a gran escala, alto consumo de recursos, curva de aprendizaje pronunciada.

**OpenTelemetry**

OpenTelemetry (OTel) es un proyecto abierto de la CNCF que busca estandarizar la forma en que las aplicaciones generan, recolectan y exportan métricas, logs y trazas. Su gran fortaleza es que no se centra en el almacenamiento o la visualización, sino en proporcionar un lenguaje común que puede integrarse con herramientas como Prometheus, Jaeger, Grafana o ELK. OpenTelemetry es totalmente gratuito y está pensado para ser la capa intermedia que facilite la interoperabilidad en entornos de múltiples proveedores.

* Ventajas: estándar abierto, integración con casi cualquier backend de observabilidad, evita el vendor lock-in.

* Desventajas: todavía está en evolución, algunas funciones no están 100% maduras, requiere herramientas externas para almacenamiento y visualización.

**Datadog**

Datadog es una plataforma comercial de observabilidad en la nube que integra métricas, logs, trazas, seguridad y experiencia de usuario en un solo lugar. Está pensada para empresas que buscan una solución lista para usar sin tener que montar su propia infraestructura de observabilidad. Datadog no es gratuito, aunque ofrece pruebas temporales.

* Ventajas: interfaz intuitiva, soporte integral para múltiples servicios cloud, despliegue rápido, alertas avanzadas.

* Desventajas: costo elevado en grandes entornos, dependencia de un proveedor externo, menos flexible que herramientas open source.

**New Relic**

New Relic es otra plataforma SaaS de observabilidad muy popular en grandes organizaciones. Ofrece visibilidad completa del rendimiento de aplicaciones, microservicios, infraestructura y experiencia del usuario final. Su enfoque principal es el Application Performance Monitoring (APM), aunque también soporta métricas, logs y trazas. New Relic tiene un plan gratuito limitado, pero para entornos medianos o grandes se requieren planes pagos.

* Ventajas: visión unificada del rendimiento de aplicaciones, fácil integración con frameworks y lenguajes, dashboards listos para usar.

* Desventajas: puede ser costoso a gran escala, menos personalizable que soluciones open source, consumo de recursos del agente en aplicaciones críticas.

# 4. Cómo detectar y solucionar fallos en microservicios con observabilidad. 

Respuesta formal:

La observabilidad permite detectar fallos en microservicios mediante el análisis combinado de métricas (para identificar anomalías), logs (para comprender el contexto del error) y trazas (para ubicar el punto exacto del fallo en el flujo de servicios). Con esta información, los equipos de desarrollo y operaciones pueden aplicar correcciones rápidas, optimizar recursos y prevenir la recurrencia de problemas.

Explicación didáctica:
Cuando algo no funciona en una aplicación hecha de microservicios:
1. Métricas → Te avisan que algo anda mal (ejemplo: el tiempo de respuesta está muy alto).
2. Logs → Te cuentan la historia de lo que pasó justo antes del error.
3. Tracing → Te dice exactamente en qué servicio se trabó el proceso.

Con esa información, los equipos pueden resolver el problema mucho más rápido y evitar que se repita. De esta manera, las alertas es un aspecto esencial en la observabilidad de microservicios, ya que brindarán únicamente notificaciones frente a los incidentes más importantes, garantizando la adecuada distribución del equipo a las áreas que más requieren de soporte, con el fin de concetrar esfuerzos. De esta manera, las alertas y notificaciones son creadas a partir de umbrales o condiciones, tales como bajo espacio en disco, altas temperaturas, entre otros. 

Por otro lado, aspectos cómo la redundancia del sistema permitirán reaccionar frente a fallos en un componente principal, garantizando al continuo funcionamiento del sistema. En este sentido, algunas otras estrategias para la solución de fallos son:

- Rollback: En caso de que la versión nueva este fallando, se devuelve a la versión previa más estable.
- CircuitBreaker: Evitan que un sistema afecte a los demás, de modo que si falla un microservicio, no afecta a los otros, sino que se retorna un mensaje de indisponibilidad del servicio.
- Autoescalado: Consiste en la creación de más contenedores o microservicios frente a un aumento de carga significativo, definido usualmente por un umbral.
- Caché y Fallback: La caché guarda consultas y operaciones realizadas, evitando volver a hacer recalcular. El fallback es el plan de respaldo, que devuelve un aproximado o una respuesta controlada, frente al fallo del microservicio.


# 5. Prueba de Concepto

En lo que concierne a la prueba de concepto, se realizó una medición de variables de un computador, tales como temperatura de la CPU, memoria RAM disponible, entre otras, mediante el uso de NodeExporter. Del mismo modo, se utilizó Proteus, encargado de recopilar la data expuesta de NodeExporter cada 15 segundos, para posteriormente ser graficada en grafana, permitiendo una visualización de las variables del equipo de una manera más comprensible y eficaz. De esta manera, se ejecutaron instrucciones que permitieron modificar ciertas métricas, con el fin de visualizar los cambios y la transición de las variables en el tiempo, resaltando la importancia de la observabilidad en el mundo laboral.

**Link del Video Demostrativo de la PoC**:https://youtu.be/OW4XGX5pBbQ

![DashBoard](https://github.com/Joel-109/Observabilidad_en_Microservicios/blob/main/Screenshot%20from%202025-09-28%2023-35-47.png)
## 6. Referencias 

[1] IBM. (s.f.). ¿Qué es la observabilidad? Recuperado el 27 de septiembre de 2025, de https://www.ibm.com/mx-es/think/topics/observability

[2] Splunk. (s.f.). What are distributed systems? Splunk Blogs. Recuperado el 27 de septiembre de 2025, de https://www.splunk.com/en_us/blog/learn/distributed-systems.html

[3] Cougil, R. (2019, 11 de noviembre). Software, observabilidad: logs, métricas y trazabilidad. Medium. https://medium.com/@rcougil/software-observabilidad-logs-m%C3%A9tricas-y-trazabilidad-d5bcca56608d


Wikipedia – Prometheus (software). Explica el origen de Prometheus, su incorporación a la CNCF y sus características principales.
[https://en.wikipedia.org/wiki/Prometheus_(software)](https://en.wikipedia.org/wiki/Prometheus_(software)?utm_source=chatgpt.com)

Medium – Pros and Cons of Prometheus. Describe ventajas como la integración con Kubernetes y desventajas como el almacenamiento a corto plazo.
https://medium.com/@dogabudak/pros-and-cons-of-prometheus-b04ab3afcbf7

Medium – Prometheus: A Powerful Monitoring Solution. Análisis sobre la flexibilidad de PromQL y casos de uso comunes.
https://medium.com/@b0ld8/prometheus-a-powerful-monitoring-solution-pros-cons-ed8f193939ad

Dynatrace Blog – What is Prometheus?. Discute cómo funciona Prometheus y sus limitaciones en grandes entornos.
[https://www.dynatrace.com/news/blog/what-is-prometheus/](https://www.dynatrace.com/news/blog/what-is-prometheus/?utm_source=chatgpt.com)

SigNoz – What Are The Benefits of Prometheus?. Expone beneficios clave como el descubrimiento de servicios y la gran comunidad de soporte.
[https://signoz.io/guides/what-are-the-benefits-of-prometheus/](https://signoz.io/guides/what-are-the-benefits-of-prometheus/?utm_source=chatgpt.com)

MetricFire Blog – Prometheus vs. ELK. Comparación de Prometheus con ELK Stack, ventajas y limitaciones de cada enfoque.
[https://www.metricfire.com/blog/prometheus-vs-elk/](https://www.metricfire.com/blog/prometheus-vs-elk/?utm_source=chatgpt.com)

Last9 Blog – OpenTelemetry vs. ELK. Explicación sobre diferencias, ventajas y casos de uso entre ambas tecnologías.
[https://last9.io/blog/opentelemetry-vs-elk/](https://last9.io/blog/opentelemetry-vs-elk/?utm_source=chatgpt.com)

Medium (Cloud Native Daily) – Harnessing OpenTelemetry with Jaeger, ELK and Prometheus. Describe cómo OpenTelemetry se integra con Jaeger, Prometheus y ELK.
[https://medium.com/cloud-native-daily/harnessing-opentelemetry-with-jaeger-elk-and-prometheus-e06360de831a](https://medium.com/cloud-native-daily/harnessing-opentelemetry-with-jaeger-elk-and-prometheus-e06360de831a?utm_source=chatgpt.com)

Grafana Labs – Jaeger Data Source. Documentación oficial de cómo Grafana integra Jaeger para trazabilidad.
[https://grafana.com/docs/grafana/latest/datasources/jaeger/](https://grafana.com/docs/grafana/latest/datasources/jaeger/?utm_source=chatgpt.com)

Delfia - Estrategias de Observabilidad para respuestas rápidas en TI
https://cl.delfia.tech/blog/2025/03/28/estrategias-de-observabilidad-para-respuestas-rapidas-en-ti/

Medium - Observability in Modern Microservices Architecture
https://medium.com/squareops/observability-in-modern-microservices-architecture-40b9ad5d7f06
