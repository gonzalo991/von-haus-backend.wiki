 *Define un modelo de mongoose para los artículos de una aplicación, especificando la estructura de los documentos de artículo y proporcionando un modelo que puede ser utilizado para interactuar con la colección de artículos en la base de datos MongoDB:*

1. Importación de Módulos:

- Se importa el módulo mongoose, que se utiliza para interactuar con MongoDB.
- Se importa el objeto Schema de mongoose, que se utiliza para definir la estructura de los documentos en MongoDB.

2. Definición del Esquema de Artículo:

- Se crea un nuevo objeto ArticleSchema utilizando el constructor Schema de mongoose.
- El esquema define la estructura de los documentos de artículo en la base de datos.
- El esquema contiene los siguientes campos: <br><br>
**titulo**: Tipo *String*, representa el título del artículo.<br>
**subtitulo**: Tipo *String*, representa el subtítulo del artículo.<br>
**texto**: Tipo *String*, representa el contenido del artículo.<br>
**image**: Tipo *String*, representa la ruta de la imagen asociada al artículo. Se establece como obligatoria (required: true).<br>
Se especifica la opción **timestamps**: true, que añade automáticamente campos de *timestamp* (createdAt y updatedAt) a cada documento de artículo para realizar un seguimiento de cuándo se creó y se actualizó.

3. Creación del Modelo de Artículo:

- Se utiliza el método mongoose.model() para crear un modelo llamado Article utilizando el esquema definido anteriormente.
- El primer parámetro es el nombre del modelo en singular ('articulo'), que se utilizará como nombre de la colección en la base de datos MongoDB.
- El segundo parámetro es el esquema (ArticleSchema) que define la estructura de los documentos del modelo.

4. Exportación del Modelo de Artículo:

- Se exporta el modelo de artículo (Article) para que pueda ser utilizado en otros archivos de la aplicación.