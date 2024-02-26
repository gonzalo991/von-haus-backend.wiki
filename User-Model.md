 *Éste código define un modelo de mongoose para una galería de imágenes en una aplicación, especificando la estructura de los documentos de la galería y proporcionando un modelo que puede ser utilizado para interactuar con la colección de galería en la base de datos MongoDB:*

1. Importación de Módulos:

- Se importa el módulo mongoose, que se utiliza para interactuar con MongoDB.
- Se importa el objeto Schema de mongoose, que se utiliza para definir la estructura de los documentos en MongoDB.

2. Definición del Esquema de Galería:

- Se crea un nuevo objeto GallerySchema utilizando el constructor Schema de mongoose.
- El esquema define la estructura de los documentos de galería en la base de datos.
- El esquema contiene los siguientes campos:<br><br>
**titulo**: Tipo String, representa el título de la imagen en la galería.<br>
**image**: Tipo String, representa la ruta de la imagen en la galería. Se establece como obligatoria (required: true).<br>
**descripcion**: Tipo String, representa una descripción opcional de la imagen en la galería.<br>
**Se especifica la opción timestamps**: true, que añade automáticamente campos de timestamp (createdAt y updatedAt) a cada documento de galería para realizar un seguimiento de cuándo se creó y se actualizó.

3. Creación del Modelo de Galería:

- Se utiliza el método mongoose.model() para crear un modelo llamado Gallery utilizando el esquema definido anteriormente.
- El primer parámetro es el nombre del modelo en singular ('galeria'), que se utilizará como nombre de la colección en la base de datos MongoDB.
- El segundo parámetro es el esquema (GallerySchema) que define la estructura de los documentos del modelo.

4. Exportación del Modelo de Galería:

Se exporta el modelo de galería (Gallery) para que pueda ser utilizado en otros archivos de la aplicación.