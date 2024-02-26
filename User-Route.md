 *Este archivo define las rutas para la gestión de usuarios en una aplicación Express, especificando los controladores que manejan cada ruta y el middleware necesario para la autenticación de usuarios:*

1. Importación de Módulos:

Se importan los módulos necesarios, como express, Controller (controladores de usuarios) y Authentication (middleware de autenticación JWT).

2. Configuración de Rutas:

Se crea un nuevo objeto route utilizando express.Router(), que se utilizará para definir las rutas relacionadas con la gestión de usuarios.

3. Definición de Rutas:

Se definen las siguientes rutas para realizar operaciones relacionadas con la autenticación de usuarios:<br><br>
**POST** /login: Permite iniciar sesión de usuario (público).<br>
**GET** /panel: Permite obtener el panel de administración de usuarios (privado).<br>

4. Middleware de Autenticación:

La ruta que obtiene el panel de administración de usuarios utiliza el middleware Authentication para verificar la validez de los tokens JWT proporcionados en las solicitudes.

5. Exportación de Rutas:

Se exporta el objeto route para que pueda ser utilizado por el servidor principal de la aplicación para enrutar las solicitudes HTTP relacionadas con la gestión de usuarios.