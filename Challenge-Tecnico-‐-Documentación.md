# Challenge Técnico - Ualá

El propósito de este repositorio es recopilar toda la documentación necesaria que complementa el desarrollo del Challenge Técnico Backend.

A continuación se adjunta el detalle técnico de arquitectura, junto a las decisiones tomadas y tradeoffs contemplados para el mismo.

## Archivos adjuntos
### Challenge 
[Challenge Backend.pdf](https://github.com/user-attachments/files/20695141/Challenge.Backend.pdf)

### Diagrama completo arquitectura y flujos

[Arquitectura y flujo de Tweets.pdf](https://github.com/user-attachments/files/20696933/Arquitectura.Tweets.6.pdf)

### Assumptions extra
[assumptions.txt](https://github.com/user-attachments/files/20696936/assumptions.txt)

## Análisis del Challenge

### Arquitectura general y distribución de código

Se optó por una **Arquitectura CLEAN** (por capas), orientada principalmente a desarrollar la lógica de negocio en los casos de uso. Se hizo un fuerte enfoque en la distribución por capas y el principio de Single Responsability, para reducir el acoplamiento de funciones y dejar un esquema muy escalable a futuro con nuevas funcionalidades. Se puede ver esto en detalle en el diagrama de arquitectura adjunto.

#### Distribución de código
Como breve resumen, la logica principal esta distribuida en los componentes **Timelines**, **Tweets** y **Follows**. 

Cada componente posee: 
- **Domain**: Capa de dominio donde se alojan las definiciones de modelos, los campos que se utilizan y sus conversiones.

- **Repository**: Capa encargada de operar sobre las fuentes de información y disponibilizar funciones para ello. En este proyecto manejan operaciones sobre DynamoDB y Redis. Idealmente deberian disponibilizar las funciones básicas de CRUD.

- **Service**: Capa encarga de orquestar el llamado al repositorio y transformar la información o extenderla de ser necesario. En este proyecto disponibilizan funciones como Search, Get o Update. Es la capa que utilizan los casos de uso, tanto del componente que lo declara, como de componentes externos. Poseen interfaces dentro de su paquete para mockear al repositorio.

- **Usecase**: Logica de implementación puntual para un flujo específico. Se construye con los servicios y dependencias necesarias para su funcionamiento. Hacen uso de los servicios inyectados mediante interfaces declaradas dentro del mismo paquete y facilitar la inyección de dependencias.

Se generó un patron de **autoprovisionamiento** (archivos provider.go), donde cada capa disponibiliza una función para construirla, la cual se va utilizando por capas hasta llegar al entrypoint.

En cuanto al resto del proyecto, se distribuye en capas asociadas a la infraestructura que las aloja, por ejemplo: 

- **cmd/twitter/http**: Posee un main.go que levanta el API Gateway para servir los endpoints de entrada necesario.
- **cmd/twitter/snssqs**: Posee, por carpeta, el worker que se levanta para atender los mensajes recibidos al SQS suscripto a un SNS particular. Por ejemplo, **ProcessNewFollow**.

- **cmd/twitter/sqs**: Posee tambien por carpeta los workers que atienden los mensajes de su respectiva cola SQS plana. Por ejemplo, **PopulateTimelineCache**.

Por otro lado tenemos: 
- **Adapters**, donde se centraliza la creación de componentes externos (redis, sns y sqs)
- **Localstack**, carpeta provista para levantar localmente toda la infraestructura
- **Docker**, similar a la anterior
- **Pkg**, donde se generan los paquetes necesarios para inicializar servicios como **Logger** o DynamoDB.

#### Patrón de integración 

- **Implementación Serverless**. Se simulan los servicios de **AWS**, entre ellos SNS, SQSS, DynamoDB y Redis. Se ejecutan localmente mediante LocalStack y se coordina su setup mediante Docker.


#### Motivos de esta decisión

Se optó por esta arquitectura debido a que nos permite escalar cada componente según la demanda que va surgiendo. Imaginando un escenario real, la posibilidad de escalar horizontalmente es clave, así como poder hacer cambios de infraestructura sin practicamente cambios en el acoplamiento a la misma.

Nos permite manejarnos tanto en flujos sincronos como asincronos de manera limpia y precisa.

El uso de lambdas reduce fuertemente costos en un sistema distribuido, debido a su tiempo de vida acotado, así como nos permite intercomunicar distintas partes del proceso de forma seamless.

Por último, en cuanto al testing, este tipo de arquitectura nos permite enfocarnos mucho más hacia el testeo de la lógica de negocio como tal (principalmente testing de usecases), ya que nos da facilidad para inyectar dependencias mockeando todo lo necesario.

### Por qué se utilizó Event Driven

Elegí optar por una arquitectura Event Driven ya que nos permite un gran desacoplamiento de componentes y mucha facilidad de escalar procesos críticos, los cuales se aislan mediante Single Responsability para que su carga operativa sea mínima.

Poder apalancarnos en una arquitectura Event Driven también nos habilita el uso de colas de mensajeria y publicacion de eventos, lo cual nos otorga una gran resiliencia y tolerancia a errores (por ejemplo mediante DLQ o retries). Si una parte del flujo falla, el resto sigue operando. 

Es una arquitectura bastante moderna y actualizada a lo que hoy se utiliza en sistemas distribuidos de gran alcance.

Por último, creo que da una gran facilidad de troubleshooting, ya que al ser partes desacopladas de un mismo flujo, podemos detectar rápidamente donde se está afectando y solucionarlo.

### Por qué se utilizó Serverless

Principalmente utilicé Serverless porque se alinea muy bien con Event Driven. Pero además de eso, nos reduce mucho la carga operativa de manejar instancias que deben ser escaladas manualmente. Serverless nos provee una escalabilidad automática y un mejor servicio en cuanto a costos, ya que solo pagamos por lo que se utiliza, a diferencia de tener una instancia hosteada todo el día.

Por último, tambien simplifica el proceso de deploys y recuperación ante fallos.


### Componentes externos

#### Storage

Para el storage de este challenge opté por DynamoDB como fuente de verdad, ya que está alineado a la premisa de una arquitectura Event Driven y Serverless. 

Dynamo nos provee escalabilidad automática y una gran optimización para sistemas distribuidos. Performa de gran manera con throughputs altos de lectura y nos abstrae de administrar bases de datos más complejas.

Por otro lado, utilizamos Redis solo para el componente de Timeline. Dado que estamos optimizando hacia las lecturas, es de vital importancia poder servir dichas lecturas en el menor tiempo posible.

Para ello, se optó por Redis como servicio de caché distribuido para optimizar el uso de usuarios más activos y reducir carga a la base de datos.

Se configuró Redis con un TTL, a la par de una lógica de Lazy Caching que nos permite generar una nueva entrada en Redis solo para los usuarios activos, reduciendo así el tamaño de la misma y optimizando solo lo que nos interesa optimizar.

Cabe aclarar que se utiliza un patrón de Cache Aside para esto, donde el Redis es la primer barrera para obtener información, pero siempre la fuente de verdad será nuestro Dynamo.
#####  Por qué DynamoDB vs SQL (RDS)

En este Challenge considero que, si bien podemos usar SQL en cuanto a terminos de performance, no se justifica tanto dado que: 

- Estamos optimizando para escalar con millones de usuarios y SQL puede hacer bottleneck de infraestructura si no se maneja correctamente
- No vamos a hacer uso de las relaciones, por lo que pierde sentido una base relacional. 
- En escalas masivas, no tenemos que preocuparnos de particionar o hacer sharding.

Dynamo nos permite 
-  Evolucionar el esquema sin necesidad de migraciones.
-  Mayor optimización de costos
-  Un sistema de TTL para expirar registros innecesarios

#### Message Brokers

##### SNS

Optamos por el uso de SNS para publicar novedades de forma asíncrona y disparar distintos flujos a raiz de un evento. 
De la manera que está planteada la arquitectura, se piensa en que el servicio puede publicar a un SNS un evento, ya sea de creación, modificacion, etc. De esta forma, si una Queue lo necesita, puede activar sus flujos a raiz de la acción sobre un componente específico.

Esto nos permite distribuir de forma muy atómica y escalar sin límites a la hora de construir servicios.

##### SQS

Se utiliza SQS para gestionar las colas de mensajeria, tanto suscriptas a SNS como planas. Poseen DLQ para gestionar errores.

##### Idempotencia

Todas las queues poseen idempotencia de mensajes utilizando Redis y un TTL para cada registro. Esto garantiza que cada mensaje se procese una sola vez. En caso de error, la Key de Idempotencia se borra para permitir reintentos.

### Breve Resumen de Implementación

Todo el detalle de implementación se encuentra en el diagrama de arquitectura y flujos.

Sin embargo a modo introductorio, dejo un pequeño resumen. 
La solución disponibiliza 3 endpoints: 
- Creacion de Tweet
- Follow de un usuario a otro
- Ver timeline del usuario

#### Creación de Tweet
Se recibe el request por API y se procesa, utilizando el servicio de Tweets para crear un nuevo tweet y validar algunos puntos como que la cantidad de caracteres no supere los 280.

Si el tweet es válido, se crea en DB y se publica un evento de creación via SNS. Una vez hecho esto,  se devuelve un mensaje de éxito al usuario

El evento de creación es escuchado por un SQS suscripto al SNS de Tweets, que detecta una novedad y la procesa. Recibe el tweet creado, que contiene el usuario que lo creó. Este punto es donde se hace uso del patrón fanout, ya que se buscan todos los seguidores que posee el usuario que twitteó y se inserta en el timeline de cada uno el tweet creado. 

El proceso de actualizar el timeline de cada usuario se hace en una lambda aparte, asociada a un SQS. El SQS de OrchestrateFanOut envia un mensaje por cada usuario al que se le debe actualizar el timeline, junto con el tweet. Esto es recibido por el SQS de UpdateTimeline, el cual procesa el mensaje y actualiza el timeline del usuario con el nuevo tweet.

#### Nuevo Follow
Similar al proceso de Creación de Tweet, se recibe por API un POST que contiene el usuario que sigue y el usuario seguido (followerId y followedId). Esta relación se persiste en DB mediante el servicio de follows y se publica la novedad al SNS de Follows.

El SNS de Follows es escuchado por el SQS de ProcessNewFollow, que va a encargarse de actualizar el timeline del usuario seguidor con los tweets del usuario seguido. Para ello, captura algunos tweets recientes,  por ejemplo 10, del usuario seguido y los envia al SQS de UpdateTimeline para que sean insertados en el timeline del usuario seguidor.

Esto mantiene al usuario con el timeline actualizado, ya que puede ver los tweets de la nueva persona que ha seguido.

#### Get Timeline
Al igual que los procesos anteriores, se recibe un GET con el usuario como path param. Se procesa el request en el usecase, mediante un get al servicio. El mismo hace un Get al Redis, buscando si existe el timeline. Si el timeline requerido no existe, se busca en DynamoDB. 
De acá se disparan distintos flujos asincronos: 
- Si se encontró en Dynamo el timeline pero no en Cache, se envia un mensaje a la queue de PopulateTimelineCache, la cual va a guardar el registro en caché para la próxima consulta, ya que el usuario está activo.
- Si no se encontró en Dynamo un timeline (caso borde donde se expiraron los tweets del timeline del usuario), se llama a RebuildTimelineCache, un proceso de fallback donde se hace Fan In del timeline, viendo a que usuarios sigue el usuario que consulto el timeline, se recopilan tweets y se recrea un timeline. Este proceso es asincrono y se verá impactado en el proximo get timeline que haga.

### Algunos patrones utilizados en el diseño

#### Fan-out
Se utilizó para diseñar el uso de timeline y practicamente ordena la solución.

Usé este patrón porque se solicitó en el ejercicio optimizar la solución hacia las lecturas y no las escrituras. De haber sido al reves, el patrón correcto habria sido Fan In.  Nos permite bajo un evento, disparar N acciones o registros.

##### Cómo usamos Fan Out ? 

Cuando se publica un Tweet, se capturan todos los seguidores del usuario y se inserta dicho tweet en el timeline de cada uno de los seguidores. Esto optimiza fuertemente la lectura, a costa de escrituras masivas y lentas.

#### Lazy Caching y Cache Aside

Como mencionamos anteriormente, se utilizan estos patrones para optimizar las lecturas mediante el uso de Caché, apalancada en DynamoDB como fuente de verdad.


### Algunos tradeoffs

- Se implementó TTL en la tabla de Timeline ya que se asume que para un servicio con millones de usuarios va a haber un alto tráfico de tweets, lo que genera un timeline muy cargado de registros para el usuario. Como van apareciendo tweets todo el tiempo, los tweets que tengan, por ejemplo, 2 días de su creación, ya no interesa tanto mostrarlos, por lo que el registro se eliminará a los 2 días del timeline. Cabe destacar que el tweet seguira existiendo en la tabla de Tweets, pero esto reduce enormemente los costos de almacenamiento y optimiza la tabla.

- Se hace el tradeoff de tener consistencia eventual (momentos donde no está sincronizado el timeline con los ultimos tweets), a costa de de una estructura mucho más escalable y eficiente. Además refuerza el estimulo del usuario de seguir consultando su timeline nuevmaente. Esto prioriza throughput y performance aceptando ventanas cortas de inconsistencia entre los timelines y la DB

- Vamos a mostrar tweets en el timeline que ya hayan sido mostrados en un timeline anterior. La decisión es que si bien aportaría una fluidez notoria al contenido que consume el usuario, implicaría cargar de muchos mas tweets y dado el contexto acotado del ejercicio, no vale la pena invertir tiempo en algo que terminaría siendo más engorroso en la experiencia inicial.

-  Como tradeoff, ante un nuevo tweet, vamos a actualizar el timeline en Dynamo pero no en Caché, ya que podemos tener condiciones de carrerar y gran complejidad de procesamiento en memoria, a cambio de esperar unos minutos a que el TTL expire y se actualice el timeline con lo último.