## Componentes

### API (cmd/api/main.go)
El punto de entrada del sistema es el archivo main.go, que se encuentra en la carpeta cmd/api. Este archivo es responsable de inicializar los componentes principales de la aplicación, tales como:

- Routes: Configura las rutas del API utilizando el framework GIN.
- Base de datos: Configura la conexión con la base de datos, ya sea SQLite en memoria o PostgreSQL, según la configuración especificada al ejecutar el comando run. Si no se especifica la DB a utilizar, por defecto se usará sqlite
- Redis: Si el servidor Redis está disponible en local, se inicializa para optimizar las lecturas de los timelines y seguidores. Si Redis no está presente, la aplicación utilizará directamente la base de datos SQL para obtener los datos.

Base de Datos (SQLite/PostgreSQL).

La base de datos es el componente central del sistema donde se almacenan los tweets, usuarios, y seguidores. Se utiliza SQLite como base de datos en memoria durante el desarrollo y pruebas, la cuál realiza la creación automática de tablas al iniciar el proyecto. En producción, PostgreSQL puede ser utilizado como alternativa, gracias a la implementación de un patrón de Factory que permite cambiar de base de datos de manera sencilla sin afectar el código.

Caché (Redis)

Para optimizar las lecturas y mejorar el rendimiento, se utiliza Redis como caché. Esta tecnología almacena en memoria datos frecuentes como los timelines de los usuarios y la información de los seguidores o seguidos de un usuario. Esto reduce la carga sobre la base de datos y mejora significativamente el tiempo de respuesta, especialmente cuando la cantidad de usuarios y tweets crece. Si Redis no está disponible, la aplicación sigue funcionando correctamente utilizando la base de datos SQL como respaldo.

### Servicios y Lógica de Negocio (internal/services)
La carpeta internal/services contiene la lógica de negocio principal, que incluye:

- Creación de usuarios: Permite la creación de un usuario dado un email, un nombre y una contraseña. No pueden existir dos usuarios con el mismo email.
- Posteo de Tweets: Permite a los usuarios postear tweets, los cuales se almacenan en la base de datos SQL.
- Seguimiento de Usuarios: Implementa la funcionalidad de seguimiento entre usuarios, permitiendo a un usuario seguir a otro.
- Obtención de Timelines: El timeline de un usuario incluye los tweets de los usuarios a los que sigue. Primero se consulta a Redis para ver si la información ya está almacenada en caché. Si Redis contiene el timeline, se devuelve directamente desde allí. Si no es así, se realiza una consulta a la base de datos SQL, se guarda la información en Redis para futuras consultas y, finalmente, se devuelve el timeline al usuario.

### Controladores (internal/controllers)
Los controladores, ubicados en la carpeta internal/controllers, gestionan las peticiones entrantes de los usuarios. Cada controlador se encarga de interactuar con los servicios para ejecutar la lógica de negocio adecuada, como publicar un tweet o seguir a un usuario, y devolver la respuesta apropiada al cliente junto al código HTTP que corresponda.

### Repositorios (internal/repositories)
Los repositorios se encuentran en la carpeta internal/repositories y son responsables de interactuar directamente con la base de datos (SQLite o PostgreSQL o Redis). Encapsulan la lógica de acceso a datos, facilitando la persistencia de los tweets y las relaciones de seguimiento entre los usuarios. Los repositorios son utilizados por los servicios para realizar las operaciones necesarias en la base de datos.

### Rutas (internal/routes)
Las rutas se definen en la carpeta internal/routes y se organizan en varios archivos, como index_routes.go, user_routes.go, tweets_routes.go, entre otros. Cada uno de estos archivos define las rutas específicas para usuarios, tweets, etc. Las rutas se centralizan en index_routes.go, que luego es importado y llamado en main.go para configurar la aplicación. Esta estructura modularizada permite una mejor organización y escalabilidad del proyecto, facilitando su mantenimiento y ampliación.
Las rutas que se pueden utilizar son:
* [POST] /users/create - Crear un usuario. Recibe por body un json con las propiedades "name", "email" y "password".
* [POST] /users_follow/create - Crea un seguimiento de un usuario a otro. Recibe por body un json con las propiedades "followerId" y "followedId".
* [POST] /tweets/create - Crea un tweet. Recibe por body un json con las propiedades "authorId" y "content".
* [GET] /ping - Endpoint para verificar el funcionamiento de la API.
* [GET] /tweets/:user_id/timeline - Retorna un listado de tweets publicados por las usuarios seguidos, el param "user_id" es el identificador del usuario seguidor.
* [GET] /users_follow/:user_id/follows/:relation_type - Retorna listado de seguidos o seguidores. El param "user_id" es el identificador del usuario que se debe retornar la informacion, el param "relation_type" es el tipo de relacion que se quiere obtener, si se quiere obtener seguidores hay que mandar la palabra "followers", si se quiere obtener seguidos hay que mandar un "following".
* [GET] /users/:user_id - Retorna la información de un usuario.

En caso de que se haga una solicitud a una ruta inexistente, la API responderá un status 404 con un mensaje "Endpoint not found".

---

## Flujo de datos

### Flujo de una solicitud para publicar un tweet:

Un usuario hace una solicitud POST a la API para publicar un tweet.
- El controlador recibe la solicitud a través de la ruta y pasa los datos a los servicios para crear el tweet.
- El servicio válida que el contenido del tweet no supere los 280 caracteres y que el usuario "creador" del tweet exista, si alguna de las dos condiciones no se cumple, se devuelve un mensaje de error al controlador, si ambas condiciones son verdaderas el servicio interactúa con el repositorio de base de datos para almacenar el tweet en SQLite (o PostgreSQL si está configurado).
- El controlador construye la respuesta y se la envía al cliente, confirmando que el tweet se ha publicado o indicando el error si corresponde.

### Flujo de una solicitud para obtener el timeline de un usuario:

- Un usuario hace una solicitud GET para ver su timeline.
- El controlador recibe la solicitud a través de la ruta y pasa los datos al servicio encargado de generar el timeline.
- El servicio consulta si el usuario que solicitó el timeline existe en la DB.
- Si el usuario existe, el servicio consulta en Redis para obtener el timeline del usuario. Si Redis no está disponible o ese timeline solicitado no está guardado, se hace una consulta directa a la base de datos.
- Si la consulta es exitosa, se devuelve al cliente los tweets de los usuarios seguidos, ordenados por fecha en forma descendente (DESC). Antes de enviar la información al usuario, si hay conexión a Redis, el caché se actualiza para optimizar futuras lecturas. Al guardar la información en Redis, se evalúa si los datos obtenidos corresponden a una "página completa", basándose en el límite (limit) de la consulta y la cantidad de datos recuperados. Este indicador (un valor booleano) permite mantener el timeline actualizado en caso de que un usuario seguido publique un nuevo Tweet. En caso de algun error, se devuelve el mensaje y código HTTP que corresponda.

A continuación, se deja adjunto del flujo general de la obtención de un timeline. En este diagrama no se contemplan los casos de errores que puede arrojar y están validados en el controller (status 500)


### Flujo de un seguimiento de usuario

- Un usuario (denominado "follower") hace una solicitud POST a la API para seguir a otro usuario (denominado "followed").
- El controlador comprueba que los IDs recibidos sean válidos.
- Si los datos son correctos (follower_id y followed_id) se los pasa al servicio encargado de gestionar los seguidores.
- El servicio valida si ambos usuarios (followerId y followedId) existen en la base de datos.
- Si alguno de los usuarios no existe, se devuelve un mensaje de error para que el controller devuelva un código de estado 404 (Not found).
- Si ambos usuarios existen, el servicio consulta al repositorio de base de datos si el follower ya sigue al followed.
- Si la relación ya existía previamente (usuario 1 sigue a usuario 2), se devuelve un mensaje de error con un código de estado 400 (Bad request).
- Si no existe relación alguna, el servicio interactúa con el repositorio de base de datos para agregar la relación de seguimiento en la tabla de follows.

### Flujo de datos: Obtención de los seguidos o seguidores de un Usuario

- Un usuario hace una solicitud GET a la API para obtener el listado de usuarios que está siguiendo o tiene como seguidores, para definir que quiere obtener, debe indicarlo por params utilizando las palabras clave followers (seguidores) o following (siguiendo).
- El controlador recibe la solicitud y comprueba que los datos recibidos sean válidos. En caso de que este todo correcto, pasa el userId y el tipo de relación (follower o following) al servicio encargado de obtener los seguidores. Caso contrario, se devuelve un status badRequest junto a un mensaje de error.
- El servicio consulta Redis para obtener el listado de los seguidos del usuario. Si la información está cacheada en Redis, se devuelve directamente desde allí.
- Si no se encuentra en la caché o Redis no está disponible, el servicio recurre a la base de datos para obtener la información y la almacena en Redis para futuras consultas.
- El controlador envía la lista de seguidos de vuelta al usuario solicitante junto a un código HTTP 200.

## Estructura de Carpetas

La estructura del proyecto está organizada de manera modular para garantizar una clara separación de responsabilidades:

- cmd:
  - api: Contiene el archivo main.go que inicializa y configura la aplicación.
- internal:
  - controllers: Controladores que gestionan las peticiones y respuestas.
  - models: Define las entidades y modelos de datos (users, tweets, follows).
  - repositories: Implementa la lógica de acceso a datos, interactuando con la base de datos.
  - routes: Configura las rutas de la API.
  - services: Contiene la lógica de negocio principal, como la publicación de tweets y la obtención del timeline.
- pkg:
  - db: Contiene la configuración y funciones para conectar a la base de datos (SQLite y PostgreSQL).
  - factory: Implementa el patrón Factory para decidir qué tipo de base de datos utilizar (SQLite o PostgreSQL).
  - redis_db: Contiene la configuración para utilizar Redis.
  - utils: Funciones generales que pueden ser reutilizadas en todo el sistema.
  - tests: Contiene las pruebas funcionales para garantizar el correcto funcionamiento del sistema.

## Escalabilidad y optimización

La arquitectura está diseñada para ser escalable y optimizada para consultas, utilizando las siguientes técnicas/tecnologías:
- Caché con Redis: Mejora la lectura de datos, especialmente para las consultas de timelines y seguidores. Redis actúa como un almacén en memoria para reducir la carga sobre la base de datos. Tambien, se contempla el caso en que Redis falle, si esto sucede, la aplicación seguirá funcionando pero haciendo las consultas directamente sobre la base de datos relacional.
- Paginado: Se implementa paginado en las consultas utilizando *limit* y *offset* para evitar que la base de datos o Redis devuelvan grandes volúmenes de datos de una sola vez.
- Bases de Datos relacional: Si bien SQLite existe para un entorno de pruebas, PostgreSQL se elige como la opción para la base de datos en un entorno de producción debido a varias razones que están relacionadas con la escalabilidad y optimización:

  - Rendimiento en Lecturas y Escrituras: PostgreSQL es conocido por su capacidad para manejar un gran volumen de transacciones concurrentes, tanto de lecturas como escrituras, lo cual es fundamental en un escenario con un gran número de usuarios, seguidores y/o tweets.
  - Soporte para Operaciones Distribuidas y Replicación: Permite la configuración de replicas y clústers, lo que facilita la escalabilidad horizontal, es decir, distribuir la carga entre múltiples servidores. 
  - Rendimiento optimizado: Tiene un motor de consultas avanzado y soporta índices, optimizaciones
  de consultas y otras características que lo convierte en una buena opción para aplicaciones que requieren un alto rendimiento.