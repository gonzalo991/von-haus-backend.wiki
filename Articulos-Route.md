*Este archivo define las rutas para la gestión de artículos en una aplicación Express, especificando los controladores que manejan cada ruta, así como los middleware necesarios para la autenticación de usuarios y el manejo de archivos:*

1. Importación de Módulos:

Se importan los módulos necesarios, como express, Controller (controladores de artículos), Authentication (middleware de autenticación JWT) y upload (middleware de Multer para manejar la carga de archivos).

2. Configuración de Rutas:

Se crea un nuevo objeto route utilizando express.Router(), que se utilizará para definir las rutas relacionadas con los artículos.

3. Definición de Rutas:

Se definen varias rutas para realizar operaciones CRUD en los artículos. Cada ruta especifica el método HTTP correspondiente, la URL de la ruta, una descripción de la funcionalidad y el nivel de acceso requerido.

4. Middleware de Autenticación:

Las rutas que requieren autenticación (como agregar, editar y eliminar artículos) utilizan el middleware Authentication para verificar la validez de los tokens JWT proporcionados en las solicitudes.

5. Middleware de Multer:

La ruta para agregar y editar artículos utiliza el middleware de Multer (upload.single('image')) para manejar la carga de imágenes asociadas a los artículos.

6. Exportación de Rutas:

Se exporta el objeto route para que pueda ser utilizado por el servidor principal de la aplicación para enrutar las solicitudes HTTP relacionadas con los artículos.