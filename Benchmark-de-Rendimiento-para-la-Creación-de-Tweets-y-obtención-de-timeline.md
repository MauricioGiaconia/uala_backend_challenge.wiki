## Objetivo del Benchmark

El objetivo de este benchmark es evaluar el rendimiento de la creación de tweets y la obtención de un timeline utilizando PostgreSQL como base de datos y Redis como caché para mejorar la velocidad de las lecturas. Este proceso simula una red social donde los usuarios crean tweets que deben ser accesibles rápidamente, y Redis juega un papel importante en mejorar la eficiencia de las consultas.

## Configuración del entorno

El entorno de prueba está configurado con los siguientes componentes:

PostgreSQL: Base de datos principal donde se almacenan los tweets y las relaciones entre usuarios.

Redis: Caché que se utiliza para almacenar temporalmente los tweets más recientes, mejorando el tiempo de respuesta de las consultas subsecuentes.

## Requisitos para ejecutar el benchmark

- Base de datos PostgreSQL configurada y ejecutándose.
- Archivo .env con configuraciones correctas de base de datos y ubicado en la carpeta "benchmark".
- Relación de seguidores: El usuario con ID 3 debe seguir al usuario con ID 1.
- Redis debe estar operativo. Si no está en funcionamiento, las lecturas se harán directamente desde la base de datos.

---

## Resultados de los Benchmark

### Prueba 1: Creación de Tweets y obtención de Timeline con Redis Activo
En esta prueba, Redis se utilizó como caché para almacenar los timelines consultados. Esto permitió reducir el tiempo de ejecución y manejar un mayor volumen de peticiones.

#### Resultados:
- Tiempo total de ejecución: 5732328 ns (aproximadamente 5,73 ms)
- Tiempo total de ejecución por petición (aproximado): 26912,33 ns
- Total de peticiones: 213
Captura de Resultados: 

![con_cache_prueba_2](https://github.com/user-attachments/assets/58b17184-3693-4a8a-8119-e3c7b1f99f37)

Análisis:
El tiempo total de ejecución fue significativamente bajo.
Redis ayudó a reducir la carga en la base de datos al manejar las peticiones de lectura de manera más eficiente, lo que permitió manejar un mayor número de operaciones por segundo.
Este resultado muestra una eficiencia considerable cuando se utiliza Redis como caché


### Prueba 2: Creación de Tweets y obtención de Timeline SIN Redis
En esta prueba, solo se utilizó la base de datos SQL para para crear Tweets y obtener el timeline consultado. Esto significó un aumento considerable en el tiempo de ejecución con menos peticiones.

#### Resultados:
- Tiempo total de ejecución: 12292197 ns (aproximadamente 12.29 ms)
- Tiempo total de ejecución por petición (aproximado): 126723,68 ns
- Total de peticiones: 97
Captura de Resultados: 

![sin_cache_benchmark](https://github.com/user-attachments/assets/97fb07b2-6f5d-4d7b-b3bc-88bfbafc71b3)

### Comparación de Resultados

| **Prueba**                  | **Operaciones** | **Tiempo Total de Ejecución** |
|-----------------------------|-----------------------------|-------------------------------|
| **Con Redis**               | 213                        | 5,73 ms                        |
| **Sin Redis (Solo PostgreSQL)** | 97                         | 12.29 ms                        |


## Conclusión

La implementación de Redis como caché reduce significativamente el tiempo de ejecución para las lecturas frecuentes, lo que resulta en un sistema más escalable y rápido a medida que crece el número de usuarios y tweets.

El benchmark sugiere que utilizar Redis es esencial para mantener un rendimiento óptimo a medida que la base de datos crece (ya que esto hace que la DB sql tarde mas), especialmente en sistemas con una gran cantidad de operaciones de lectura.
