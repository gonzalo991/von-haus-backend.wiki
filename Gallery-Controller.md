 *Este controlador se encarga de manejar las operaciones relacionadas con las tarjetas de una galería de imágenes. Aquí está una explicación detallada del código en el contexto de una wiki:*

1. Obtener Todas las Tarjetas (getCards):

- Esta función recupera todas las tarjetas de la galería desde la base de datos y las devuelve como una respuesta JSON al cliente.
- Si tiene éxito, devuelve una respuesta con estado 200 y los datos de las tarjetas.
- Si falla, devuelve una respuesta con estado 400 y un mensaje de error indicando que la carga de tarjetas falló.

2. Agregar una Tarjeta (addCard):

- Esta función agrega una nueva tarjeta a la galería de imágenes utilizando los datos proporcionados en el cuerpo de la solicitud.
- Verifica si se proporcionó una imagen adjunta.
- Si no se proporciona una imagen, devuelve una respuesta con estado 400 y un mensaje indicando que la imagen no se encontró.
- Si tiene éxito, guarda la tarjeta en la base de datos y devuelve una respuesta con estado 200 y un mensaje confirmando la adición de la tarjeta.
- Si falla, devuelve una respuesta con estado 500 y un mensaje de error indicando que ocurrió un error durante la guardia de la tarjeta.

3. Actualizar una Tarjeta (updateCard):

- Esta función actualiza una tarjeta existente en la galería de imágenes utilizando los datos proporcionados en el cuerpo de la solicitud.
- Verifica si se proporcionó una imagen adjunta.
- Si no se proporciona una imagen, devuelve una respuesta con estado 400 y un mensaje indicando que la imagen no se encontró.
- Si tiene éxito, actualiza la tarjeta en la base de datos y devuelve una respuesta con estado 200 y un mensaje confirmando la actualización de la tarjeta.
- Si falla, devuelve una respuesta con estado 500 y un mensaje de error indicando que ocurrió un error durante la actualización de la tarjeta.

4. Eliminar una Tarjeta (deleteCard):

- Esta función elimina una tarjeta existente de la galería de imágenes utilizando su ID.
- Si tiene éxito, elimina la tarjeta de la base de datos y devuelve una respuesta con estado 200 y un mensaje confirmando la eliminación de la tarjeta.
- Si falla, devuelve una respuesta con estado 500 y un mensaje de error indicando que ocurrió un error durante la eliminación de la tarjeta.