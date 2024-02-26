 *Este código constituye un controlador para gestionar las operaciones relacionadas con el inicio de sesión de usuarios y la administración de usuarios en un sistema. A continuación, se presenta una explicación detallada:*

1. Importación de módulos y configuración:

- Se importan los módulos necesarios, como el modelo de usuario (User) y jsonwebtoken para la generación de tokens de autenticación.
- Se recupera la clave secreta para firmar los tokens de autenticación desde la variable de entorno JWTKey.

2. Controlador de inicio de sesión de usuario (userLogin):

- Esta función maneja la autenticación de usuarios.
- Extrae el nombre de usuario y la contraseña del cuerpo de la solicitud.
- Busca un usuario en la base de datos que coincida con el nombre de usuario proporcionado.
- Si encuentra un usuario y la contraseña coincide, genera un token de autenticación con la información del usuario y lo devuelve como parte de la respuesta JSON.
- Si la autenticación falla (ya sea porque el usuario no existe o la contraseña es incorrecta), devuelve un mensaje de error y un código de estado 401 (No autorizado) en la respuesta.
- Si ocurre un error durante el proceso de autenticación, devuelve un mensaje de error y un código de estado 500 (Error interno del servidor).

3. Controlador del panel de administrador (adminPanel):

- Esta función obtiene los datos de todos los administradores del sistema.
- Realiza una consulta a la base de datos para recuperar todos los usuarios.
- Si tiene éxito, devuelve los datos de los usuarios como una respuesta JSON con un código de estado 200 (OK).
- Si no se encuentran datos de administradores, devuelve un mensaje indicando que los datos no fueron encontrados y un código de estado 400 (Solicitud incorrecta).
- Si ocurre un error durante la búsqueda de datos de administradores, devuelve un mensaje de error y un código de estado 500 (Error interno del servidor).

En resumen, este controlador proporciona funcionalidades para autenticar usuarios y obtener información sobre los administradores del sistema, lo que es fundamental para la gestión de usuarios y la seguridad en una aplicación.