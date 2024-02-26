 *Este archivo define las rutas para la gestión de la galería de imágenes en una aplicación Express, especificando los controladores que manejan cada ruta, así como los middleware necesarios para la autenticación de usuarios y el manejo de archivos:*

1. Importación de Módulos:

Se importan los módulos necesarios, como express, Controller (controladores de la galería), Authentication (middleware de autenticación JWT) y upload (middleware de Multer para manejar la carga de archivos).

2. Configuración de Rutas:

Se crea un nuevo objeto route utilizando express.Router(), que se utilizará para definir las rutas relacionadas con la galería de imágenes.

3. Definición de Rutas:

Se definen las siguientes rutas para realizar operaciones CRUD en la galería de imágenes:<br><br>
**GET** /cards: Obtiene todas las tarjetas de la galería (público).<br>
**POST** /addCard: Agrega una nueva tarjeta a la galería (privado).<br>
**POST** /update/:id: Actualiza una tarjeta existente en la galería (privado).<br>
**DELETE** /delete/:id: Elimina una tarjeta existente de la galería (privado).<br>

4. Middleware de Autenticación:

Las rutas que requieren autenticación (como agregar, actualizar y eliminar tarjetas) utilizan el middleware Authentication para verificar la validez de los tokens JWT proporcionados en las solicitudes.

5. Middleware de Multer:

La ruta para agregar tarjetas utiliza el middleware de Multer (upload.single('image')) para manejar la carga de imágenes asociadas a las tarjetas.

6. Exportación de Rutas:

Se exporta el objeto route para que pueda ser utilizado por el servidor principal de la aplicación para enrutar las solicitudes HTTP relacionadas con la galería de imágenes.