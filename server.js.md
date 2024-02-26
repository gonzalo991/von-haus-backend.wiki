1. Importación de Módulos:

  Se importan los módulos necesarios, como express, path, dotenv, morgan, db (base de datos), articulosRoutes, cors.

2. Carga de Variables de Entorno:

  Se carga el archivo de variables de entorno utilizando dotenv.config() para configurar las variables de entorno definidas en el archivo .env.

3. Definición del Puerto:

  Se define el puerto en el que se ejecutará el servidor obteniendo el valor de la variable de entorno PORT utilizando process.env.PORT.

4. Configuración de Middleware:
- Se configuran varios middleware: <br>
 **morgan**: Middleware de registro de solicitudes HTTP que muestra los registros en la consola en formato 'dev'.<br>
 **express.json()**: Middleware para manejar solicitudes JSON.<br>
 **express.urlencoded()**: Middleware para manejar solicitudes de formularios codificados.<br>
 **express.static()**: Middleware para servir archivos estáticos.<br>
 **cors**: Middleware para permitir solicitudes de recursos compartidos entre diferentes dominios.<br>

5. Definición de Rutas:

  Se definen las rutas de la aplicación utilizando app.use() para montar las rutas definidas en los archivos de enrutador.

6. Inicio del Servidor:

  Se inicia el servidor utilizando app.listen() en el puerto especificado. Si hay un error al iniciar el servidor, se muestra un mensaje de error en la consola. Si se inicia correctamente, se muestra un mensaje indicando el puerto en el que se estableció el servidor.