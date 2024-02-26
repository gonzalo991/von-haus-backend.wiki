 *Este código define un modelo de mongoose para los usuarios de una aplicación, utilizando un Singleton para garantizar que solo haya una instancia del modelo en toda la aplicación. Esto proporciona una forma eficiente y segura de interactuar con la colección de usuarios en la base de datos MongoDB:*

1. Importación de Módulos:

Se importa el módulo mongoose y se desestructura Schema del objeto mongoose. Schema se utiliza para definir la estructura de los documentos de la base de datos.

2. Definición del Esquema de Usuario:

- Se crea un nuevo objeto UserSchema utilizando el constructor Schema de mongoose.
- El esquema define la estructura de los documentos de usuario en la base de datos.
- El esquema contiene los siguientes campos: <br><br>
**name**: Tipo String, representa el nombre del usuario.<br>
**surname**: Tipo String, representa el apellido del usuario.<br>
**username**: Tipo String, representa el nombre de usuario único.<br>
**password**: Tipo String, representa la contraseña del usuario.<br>

3. Creación del Modelo de Usuario:

- Se utiliza el método mongoose.model() para crear un modelo llamado UserModel utilizando el esquema definido anteriormente.
- El primer parámetro es el nombre del modelo en singular ('usuarios'), que se utilizará como nombre de la colección en la base de datos MongoDB.
- El segundo parámetro es el esquema (UserSchema) que define la estructura de los documentos del modelo.

4. Creación del Singleton:

- Se define una clase UserSingleton que actúa como un Singleton para el modelo de usuario.
- En el constructor, se asegura de que solo haya una instancia del Singleton en todo el proceso de la aplicación.
- Si no existe una instancia previa del Singleton, se asigna el modelo de usuario (UserModel) al Singleton y se guarda la instancia en la propiedad instance.

5. Exportación del Singleton:

En lugar de exportar directamente el modelo de usuario, se exporta una instancia del Singleton que contiene el modelo de usuario. Esto garantiza que solo haya una instancia del modelo de usuario en toda la aplicación, evitando la duplicación y garantizando la coherencia de los datos.