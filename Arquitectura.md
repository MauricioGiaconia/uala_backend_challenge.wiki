# Arquitectura del proyecto

## Descripción

### API (cmd/api/main.go)
El punto de entrada del sistema es el archivo main.go, que se encuentra en la carpeta cmd/api. Este archivo es responsable de inicializar los componentes principales de la aplicación, tales como:

- Routes: Configura las rutas del API utilizando el framework GIN.
- Base de datos: Configura la conexión con la base de datos, ya sea SQLite en memoria o PostgreSQL, según la configuración especificada al ejecutar el comando run. Si no se especifica la DB a utilizar, por defecto se usará sqlite
- Redis: Si el servidor Redis está disponible en local, se inicializa para optimizar las lecturas de los timelines y seguidores. Si Redis no está presente, la aplicación utilizará directamente la base de datos SQL para obtener los datos.
Base de Datos (SQLite/PostgreSQL).

La base de datos es el componente central del sistema donde se almacenan los tweets, usuarios, y seguidores. Se utiliza SQLite como base de datos en memoria durante el desarrollo y pruebas, la cuál realiza la creación automática de tablas al iniciar el proyecto. En producción, PostgreSQL puede ser utilizado como alternativa, gracias a la implementación de un patrón de Factory que permite cambiar de base de datos de manera sencilla sin afectar el código.

Caché (Redis)
Para optimizar las lecturas y mejorar el rendimiento, se utiliza Redis como caché. Redis almacena en memoria datos frecuentes como los timelines de los usuarios y la información de los seguidores o seguidos de un usuario. Esto reduce la carga sobre la base de datos y mejora significativamente el tiempo de respuesta, especialmente cuando la cantidad de usuarios y tweets crece. Si Redis no está disponible, la aplicación sigue funcionando correctamente utilizando la base de datos SQL como respaldo.

#### Servicios y Lógica de Negocio (internal/services)
La carpeta internal/services contiene la lógica de negocio principal, que incluye:

- Creación de usuarios: Permite la creación de un usuario dado un email, un nombre y una contraseña. No pueden existir dos usuarios con el mismo email.
- Posteo de Tweets: Permite a los usuarios postear tweets, los cuales se almacenan en la base de datos SQL.
- Seguimiento de Usuarios: Implementa la funcionalidad de seguimiento entre usuarios, permitiendo a un usuario seguir a otro.
- Obtención de Timelines: El timeline de un usuario incluye los tweets de los usuarios a los que sigue. Primero se consulta a Redis para ver si la información ya está almacenada en caché. Si Redis contiene el timeline, se devuelve directamente desde allí. Si no es así, se realiza una consulta a la base de datos SQL, se guarda la información en Redis para futuras consultas y, finalmente, se devuelve el timeline al usuario.

#### Controladores (internal/controllers)
Los controladores, ubicados en la carpeta internal/controllers, gestionan las peticiones entrantes de los usuarios. Cada controlador se encarga de interactuar con los servicios para ejecutar la lógica de negocio adecuada, como publicar un tweet o seguir a un usuario, y devolver la respuesta apropiada al cliente junto al código HTTP que corresponda.

#### Repositorios (internal/repositories)
Los repositorios se encuentran en la carpeta internal/repositories y son responsables de interactuar directamente con la base de datos (SQLite o PostgreSQL o Redis). Encapsulan la lógica de acceso a datos, facilitando la persistencia de los tweets y las relaciones de seguimiento entre los usuarios. Los repositorios son utilizados por los servicios para realizar las operaciones necesarias en la base de datos.

#### Rutas (internal/routes)
Las rutas se definen en la carpeta internal/routes y se organizan en varios archivos, como index_routes.go, user_routes.go, tweets_routes.go, entre otros. Cada uno de estos archivos define las rutas específicas para usuarios, tweets, etc. Las rutas se centralizan en index_routes.go, que luego es importado y llamado en main.go para configurar la aplicación. Esta estructura modularizada permite una mejor organización y escalabilidad del proyecto, facilitando su mantenimiento y ampliación.

