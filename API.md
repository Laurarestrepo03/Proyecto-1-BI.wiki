El API usado para hacer las peticiones se encuentra desplegado en la URL <https://fastapi-reviews-app.onrender.com>, y cuenta con dos endpoints:

- /predict → Usado para predecir la calificación de una reseña. Devuelve un número del 1 al 5.
- /words → Usado para obtener las palabras clave de la reseña que se encuentran en el top 300 del modelo. Devuelve un arreglo de strings.

El código fuente usado para montar el API puede ser encontrado en [este repositorio](https://github.com/JP-514/fastapi-reviews-app).