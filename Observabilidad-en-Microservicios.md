Observabilidad en Microservicios 

Parcial 2

Hecho por: 
* Julián Pedraza
* Joel Alba 
* Camilo Otalora


## 1. ¿Qué es la observabilidad y por qué es clave en sistemas distribuidos? 

La palabra de "observabilidad" se define, según IBM, como la capacidad de comprender el estado interno de un sistema complejo basándose únicamente en el conocimiento de sus salidas externas, es decir, en su telemetría.

Este concepto, que originalmente proviene de la teoría del control en ingeniería, ha sido adaptado al ámbito de la tecnología. Hoy, la observabilidad es crucial para mantener la disponibilidad, el rendimiento y la seguridad de los sistemas de software modernos y de computación en la nube.
 
En esencia, la observabilidad es la capacidad de un sistema para exponer su información interna, lo que permite a los equipos entender su estado, rendimiento y comportamiento en tiempo real, facilitando la detección y resolución proactiva de problemas.

Su eficacia se basa en tres pilares fundamentales de telemetría:

1. Registros (Logs) <br>
Son registros detallados e inmutables de cada evento que ocurre en el sistema. Se utilizan principalmente para depurar y solucionar problemas específicos, ya que proporcionan un contexto completo de lo sucedido en un momento exacto.

2. Rastreos (Traces)<br>
Los rastros registran el “recorrido” de principio a fin de cada solicitud del usuario, desde la interfaz de usuario o la aplicación móvil, pasando por toda la arquitectura y de regreso al usuario.

3. Métricas (Metrics)<br>
Son medidas numéricas del rendimiento del sistema a lo largo del tiempo (como el uso de CPU, la latencia o la tasa de errores). Permiten monitorizar la salud general y las tendencias de rendimiento.


¿Cómo funcionan las herramientas de observabilidad?

Las herramientas de observabilidad generalmente automatizan tres procesos clave para ayudar a las compañías a comprender sus pilas tecnológicas con mayor claridad:


1. Recopilación de Datos<br>
Es la base de la observabilidad. Las herramientas recopilan, agregan y centralizan de forma continua toda la telemetría del sistema (métricas, registros y rastreos), incluyendo datos de CPU, memoria, latencia, disponibilidad, etc.

2. Monitorización<br>
Transforman los datos recopilados en visualizaciones accionables mediante paneles de control. Estos permiten supervisar el estado de aplicaciones, servicios y objetivos empresariales en tiempo real, utilizando herramientas como mapas de dependencias para entender las relaciones entre componentes.

3. Análisis<br>
Correlacionan y examinan los datos de múltiples fuentes para proporcionar insights prácticos. A diferencia de las herramientas tradicionales (APM), el software de observabilidad moderno se centra en métricas de nivel de servicio (SLI/SLO) y utiliza inteligencia artificial para destacar la información relevante, separando las señales importantes del "ruido".

### ¿Por qué es clave en sistemas distribuidos?

Los sistemas distribuidos están formados por múltiples nodos o dispositivos interconectados que cooperan para realizar tareas complejas. Gracias a esta colaboración, ofrecen escalabilidad, tolerancia a fallos y alto rendimiento, lo que los hace fundamentales en aplicaciones como el comercio electrónico, el renderizado de video y la computación científica.

Dentro de este panorama, las arquitecturas basadas en microservicios se han vuelto especialmente comunes. Sin embargo, su naturaleza distribuida también las hace más difíciles de gestionar y diagnosticar. Aquí es donde la observabilidad se convierte en un componente esencial, ya que permite comprender y controlar entornos complejos a través de datos de telemetría.

A continuación, se destacan los principales retos de los sistemas distribuidos y cómo la observabilidad ayuda a enfrentarlos:

1. Múltiples componentes independientes

* Cada microservicio funciona de manera autónoma, pero colabora con otros. Esto dificulta entender el sistema en conjunto.

* La observabilidad permite tener una visión unificada del estado de toda la arquitectura.

2. Comunicación en red

* Las fallas no siempre se deben al código: pueden ser por latencia en la red, errores en APIs o pérdida de mensajes.

* Con trazabilidad (traces), se puede seguir el recorrido de cada petición y localizar dónde se produce la degradación.

3. Escalabilidad y elasticidad

* Los sistemas distribuidos escalan dinámicamente (contenedores que suben o bajan según demanda).

* La observabilidad asegura que este escalamiento no afecte la disponibilidad ni los acuerdos de nivel de servicio (SLA/SLO).

4. Alta variabilidad de fallos

* Un error puede provenir de un solo microservicio y propagarse.

* Con observabilidad, los equipos detectan fallos ocultos antes de que impacten a los usuarios finales.

5. Entornos dinámicos en la nube

* En Kubernetes, Docker o servicios serverless, los contenedores aparecen y desaparecen constantemente.

* Sin observabilidad, resulta casi imposible diagnosticar problemas en tiempo real.

## 2. Diferencia entre monitoreo, logging y trazabilidad.

El monitoreo o métricas representan información agregable sobre el sistema. Son datos que permiten construir contadores o histogramas en un rango temporal, incluso en tiempo real. Su principal valor es mostrar qué ocurrió y cuándo ocurrió algo en el sistema, por ejemplo, el número de peticiones procesadas en un minuto o el porcentaje de errores en un servicio. Sin embargo, las métricas no suelen ofrecer un contexto detallado sobre el porqué de los problemas, ya que su alcance está más orientado a la visión general del comportamiento.

Por otro lado, el logging se enfoca en capturar eventos discretos acompañados de un contexto enriquecido. Este contexto añade información precisa sobre qué sucedió y en qué condiciones, lo que permite entender en detalle los errores o situaciones específicas. Aun así, el logging tiene un reto importante: genera grandes volúmenes de datos y ruido, por lo que requiere una política bien definida que determine qué se debe registrar y en qué nivel de detalle.

Finalmente, la trazabilidad (tracing) se centra en el ciclo de vida de una request. Una request es una transacción que atraviesa distintos sistemas desde su inicio hasta su fin. El tracing permite seguir esa petición a lo largo de múltiples microservicios, dividiendo su recorrido en spans que representan cada salto entre componentes. Gracias a esto, se obtiene una visión clara de cómo viaja la petición, cuánto tarda en cada paso y dónde pueden estar los cuellos de botella. Esta técnica es especialmente útil para estudiar problemas de rendimiento y depurar errores en sistemas distribuidos.


## 3. Herramientas populares: Prometheus (métricas), Grafana (visualización), Jaeger (tracing). 

Respuesta formal:
* Prometheus: Plataforma de monitoreo y recolección de métricas diseñada para sistemas distribuidos.
* Grafana: Herramienta de visualización que permite construir dashboards interactivos a partir de múltiples fuentes de datos.
* Jaeger: Sistema de trazabilidad distribuida que permite seguir el ciclo de vida de las peticiones en arquitecturas de microservicios.

Explicación didáctica:
* Prometheus:

*Es un sistema de monitoreo y recolección de métricas de código abierto desarrollado por SoundCloud.

*Está optimizado para almacenar series temporales (datos que cambian con el tiempo, como CPU, latencia o tráfico de red).

*Usa un lenguaje propio llamado PromQL para consultar métricas.

*Se utiliza especialmente en entornos cloud-native y microservicios (ejemplo: Kubernetes).

*Es gratuito y tiene una comunidad activa.

Prometheus es un sistema de monitoreo y recolección de métricas de código abierto desarrollado originalmente por SoundCloud. Está diseñado para manejar series temporales, lo que lo hace ideal para medir datos que cambian con el tiempo, como el consumo de CPU, la latencia o el tráfico de red. Su lenguaje de consultas, PromQL, permite explorar y filtrar métricas de manera flexible, y se utiliza principalmente en entornos cloud-native y microservicios, como Kubernetes. Es gratuito y cuenta con una comunidad muy activa, lo que lo convierte en uno de los estándares más utilizados para el monitoreo moderno.
* Grafana → Convierte esos números en gráficos fáciles de entender, con tableros visuales.
* Jaeger → Te muestra el “mapa” de una petición y por dónde pasó, para ver dónde se retrasó o falló.


## 4. Cómo detectar y solucionar fallos en microservicios con observabilidad. 

Respuesta formal:

La observabilidad permite detectar fallos en microservicios mediante el análisis combinado de métricas (para identificar anomalías), logs (para comprender el contexto del error) y trazas (para ubicar el punto exacto del fallo en el flujo de servicios). Con esta información, los equipos de desarrollo y operaciones pueden aplicar correcciones rápidas, optimizar recursos y prevenir la recurrencia de problemas.

Explicación didáctica:
Cuando algo no funciona en una aplicación hecha de microservicios:
1. Métricas → Te avisan que algo anda mal (ejemplo: el tiempo de respuesta está muy alto).
2. Logs → Te cuentan la historia de lo que pasó justo antes del error.
3. Tracing → Te dice exactamente en qué servicio se trabó el proceso.
Con esa información, los equipos pueden resolver el problema mucho más rápido y evitar que se repita.


## 5. Configuración de alertas y dashboards. 
 * Prueba de Concepto (PoC): 
 * Configurar un dashboard de Grafana para monitorear un sistema de microservicios

Respuesta formal:
Las alertas son reglas configuradas sobre métricas que notifican a los equipos cuando se superan ciertos umbrales (ejemplo: uso de CPU > 80%). Los dashboards son interfaces gráficas, usualmente creadas en herramientas como Grafana, que permiten visualizar en tiempo real indicadores clave del sistema, facilitando el análisis y la toma de decisiones.
Explicación didáctica:
* Alertas: Son como alarmas. Se activan cuando algo sobrepasa un límite, por ejemplo, si un servicio usa demasiada memoria o deja de responder. Sirven para reaccionar a tiempo.
* Dashboards (tableros): Son como el panel de control de un avión. Muestran en gráficos lo más importante del sistema: errores, velocidad de respuesta, cantidad de usuarios, etc. Gracias a ellos se puede ver la “salud” del sistema de un vistazo.







## 6. Referencias :D

¿Qué es la observabilidad?  noviembre de 2024 :https://www.ibm.com/mx-es/think/topics/observability 

¿Qué son los sistemas distribuidos? s.f splunk https://www.splunk.com/en_us/blog/learn/distributed-systems.html

Observabilidad: logs, métricas y trazabilidad. nov 2019, https://medium.com/@rcougil/software-observabilidad-logs-m%C3%A9tricas-y-trazabilidad-d5bcca56608d
