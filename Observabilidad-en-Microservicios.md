Observabilidad en Microservicios 

Parcial 2

Hecho por: 
* Julián Pedraza
* Joel Alba 
* Camilo Otalora

# 1. ¿Qué es la observabilidad y por qué es clave en sistemas distribuidos? 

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

En primer lugar, Los sistemas distribuidos constan de múltiples dispositivos o nodos interconectados que trabajan en colaboración para realizar tareas complejas. Se utilizan en aplicaciones como comercio electrónico, renderizado de video y computación científica, ya que ofrecen escalabilidad, tolerancia a fallas y velocidad.

En este contexto, los sistemas distribuidos que usan arquitecturas de microservicios, presentan características que los hacen complejos de gestionar:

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

# 2. Diferencia entre monitoreo, logging y trazabilidad.





### Referencias :D

¿Qué es la observabilidad?  noviembre de 2024 :https://www.ibm.com/mx-es/think/topics/observability 

¿Qué son los sistemas distribuidos? s.f splunk https://www.splunk.com/en_us/blog/learn/distributed-systems.html



