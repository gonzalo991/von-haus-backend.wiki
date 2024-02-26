 *Este controlador es una parte crucial de una aplicación de Wiki que permite realizar operaciones CRUD (Crear, Leer, Actualizar, Eliminar) en los artículos de la wiki. Aquí está una explicación detallada de lo que hace este controlador en el contexto de una wiki:*

1. Obtener Todos los Artículos (getArticle):

- Esta función busca todos los artículos en la base de datos y los devuelve como una respuesta JSON al cliente.
- Si tiene éxito, devuelve una respuesta con estado 200 y los datos de los artículos.
- Si falla, devuelve una respuesta con estado 400 y un mensaje de error.

2. Obtener un Artículo por ID (getArticleById):

- Esta función busca un artículo específico en la base de datos utilizando su ID y lo devuelve como una respuesta JSON al cliente.
- Si encuentra el artículo, devuelve una respuesta con estado 200 y los datos del artículo.
- Si el artículo no se encuentra, devuelve una respuesta con estado 404 y un mensaje indicando que el artículo no fue encontrado.

3. Agregar un Artículo (addArticle):

- Esta función agrega un nuevo artículo a la base de datos utilizando los datos proporcionados en el cuerpo de la solicitud.
- Verifica si se proporcionó una imagen y la convierte en un formato base64 antes de almacenarla en la base de datos.
- Si la adición del artículo tiene éxito, devuelve una respuesta con estado 200 y un mensaje confirmando la adición del artículo.
- Si falla, devuelve una respuesta con estado 400 y un mensaje de error.

4. Editar un Artículo (editArticle):

- Esta función actualiza un artículo existente en la base de datos utilizando los datos proporcionados en el cuerpo de la solicitud.
- Verifica si se proporcionó una imagen y la convierte en un formato base64 antes de actualizar el artículo en la base de datos.
- Si la actualización del artículo tiene éxito, devuelve una respuesta con estado 200 y un mensaje confirmando la actualización del artículo.
- Si falla, devuelve una respuesta con estado 500 y un mensaje de error.

5. Eliminar un Artículo (deleteArticle):

- Esta función elimina un artículo existente de la base de datos utilizando su ID.
- Si la eliminación del artículo tiene éxito, devuelve una respuesta con estado 200 y un mensaje confirmando la eliminación del artículo.
- Si el artículo no se encuentra, devuelve una respuesta con estado 404 y un mensaje indicando que el artículo no fue encontrado.
- Si falla por alguna otra razón, devuelve una respuesta con estado 404 y un mensaje de error.