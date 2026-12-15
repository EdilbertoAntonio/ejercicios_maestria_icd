# SQL

Una vez teniendo la matriz de embeddings lista, ya se puede subir a una base de datos, la base que se eligió es Supabase, la cual es un servicio de backend construida sobre PostgreSQL y desde la nube, se tomo esta alternativa, debido a que como es un proyecto colaborativo entre 3 personas y como trabajamos a distintos tiempos, lo más conveniente es tener alojados los datos en un lugar donde se puedan consultar independientemente quien está trabajando y quien tenga los datos guardados, además como esta construido sobre PostgreSQL es un gestor que ya se conoce y se ha trabajado en clase, por ende las consultas, creación de tablas y demás no se tendrá problemas. 

## Creación de proyecto en Supabase

Primero se necesita tener una cuenta creada en Supabase, seguido en la organización que se nos crea por defecto, podemos crear ahí nuestro proyecto, en este caso se llamó ReduccionPCA, a continuación se agregó la extensión pgvector la cual nos ayuda mucho para los casos donde tenemos demasidas columnas en una tabla (referidas normalmente a imagenes o vectores), ya que de este modo, evitamos crear muchas columnas, y poder guardar en una sola columna nuestro vector, así podemos asimilar el comportamiento de una base vectorial y por último copiamos la URI de la base para realizar la conexión con nuestro código.

## Conexión Colab - Supabase

Para realizar la conexión de Colab con Supabase se necesitaron las librerias sqlalchemy, psycopg2-binary las cuales se instalaron en el entorno, además de que en Colab se guardo en SECRETS la URI, para mantener la seguridad de la base de datos, y por último se probó la conexión para saber si hay algún problema.

## Creación de tabla e inserción de datos

Con la libreria de sqlalchemy podemos escribir codigo de SQL, directamente en python, pero con el truco de pasar el  codigo como string de python a la función conn.execute, la cual nos ayuda ejecutar la consulta en la base de datos y permitir manipularla desde python, a continuación se muestra un ejemplo de la creación de la tabla.

Aquí es importante destacar que antes de crear nuestra tabla con todos los tipos de datos, creamos la extensión vector con el motivo de tener este tipo dato que de forma nativa no existe en SQL, mediante la extensión de pgvector

Para cargar los embeddings a la tabla, se van a cargar por paquetes, para que no se inserten una por una y sea tardado, una peculariedad de la carga de los embeddings  es que en su columna si insertamos los datos con el tipo de lista de python, nos arrojará un error de tipo de dato, para evitarlo debemos de transformar cada lista en un str, así nos blindaremos de cualquier error, cast nos ayuda a transformar los datos a su tipo correspondiente, en values, está de esta manera *:label...* debido a que es la preparación para que ahí se inserte el valor correspondiente a la llave, ya que records es un diccionario

Ahora como esta es una tabla con nuestros embeddings y posteriormente buscaremos buscar imagenes similares, lo que haremos es crear un indice vectorial llamado HNSW(Hierarchical Navigable Small World), de este modo podremos acelerar ampliamente consultas y evitar que la base recorra registro por registro.

## Búsqueda de imagenes similares

Gracias a que creamos un indice vectorial con HNSW y por la extensión de pgvector obtendremos operadores de distancia, tales como <-> (para distancia euclidiana), <=> (para distancia del coseno) o <\#> (para producto interno), podemos realizar consultas de manera rápida, en el siguiente ejemplo se tomó la imagen con indice 0 del grupo de prueba (test) la cual tienen neumonia, se transformo al espacio de PCA (se normalizó (dividir entre 255), se restó el mean vector y se multiplicó por las 71 pc ) y se realizó la consulta para saber que imagenes se parecen más a ella tomando la distancia euclidiana o (métrica L2). 

Y nos devuelve un dataframe con el resultado de las 5 imagenes que más separecen:

Y por último se graficó para que de manera visual se pudiera observar las similitudes.