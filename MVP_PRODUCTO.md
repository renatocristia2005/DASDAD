# MeloBoxd — definición del MVP

## Posicionamiento

Aplicación web social de música inspirada en el modelo de Letterboxd: catálogo consultable, registro personal de escucha, valoraciones, reseñas y perfiles. La API REST es la interfaz de datos estable para la web y futuros clientes.

## Usuario objetivo inicial

Personas que escuchan álbumes de forma activa, quieren llevar un registro personal y disfrutan descubriendo música a través de reseñas y perfiles de otros oyentes.

## Trabajo que resuelve

“Quiero recordar qué álbumes escuché, qué me parecieron y descubrir música a partir de las opiniones y colecciones de otras personas”.

## Alcance del MVP cerrado

### Debe estar listo para una prueba privada

1. Registro, inicio de sesión y perfil de usuario.
2. Catálogo navegable de artistas, álbumes y canciones.
3. Búsqueda, filtros y paginación.
4. Ficha de álbum con artista, portada, tracklist y puntuación agregada basada en reseñas reales.
5. Registro de escucha con puntuación y reseña.
6. Historial personal consultable.
7. Perfiles y reseñas públicas con controles de propiedad.
8. Panel administrativo para mantener el catálogo.
9. API documentada y pruebas automatizadas de permisos, validación y operaciones principales.
10. Copias de seguridad y un procedimiento reproducible de despliegue de prueba.

### Fuera de la primera prueba

- Reseñas independientes de canciones.
- Seguimiento, feed social y comentarios.
- Listas colaborativas.
- Recomendaciones algorítmicas.
- Conexiones con películas, series y videojuegos.
- Aplicaciones nativas móviles.
- Streaming o alojamiento de audio.

## Criterios de aceptación

- Una persona nueva puede registrarse, iniciar sesión y cerrar sesión.
- Un visitante puede explorar el catálogo sin autenticarse.
- Un usuario puede crear y consultar su historial sin acceder al de otra persona.
- Un usuario no puede modificar reseñas ajenas ni escribir en el catálogo.
- Solo personal autorizado puede crear, modificar o eliminar artistas, álbumes y canciones.
- Las puntuaciones y fechas inválidas se rechazan con errores JSON claros.
- Los resultados de listas están paginados y se pueden buscar/filtrar.
- Una portada no válida o demasiado grande se rechaza.
- Los promedios se calculan desde las reseñas almacenadas; nunca se muestran cifras ficticias.
- Las pruebas automatizadas pasan tanto en SQLite de pruebas como en MySQL/MariaDB de prepublicación.

## Riesgo funcional heredado

El modelo actual permite una sola reseña por usuario y álbum. Eso impide registrar varias escuchas del mismo álbum en fechas diferentes, una diferencia importante frente a Letterboxd. Antes de invitar usuarios, se debe decidir y ejecutar una migración que separe el evento de escucha (diario) de la reseña editorial, o cambiar la restricción con una estrategia de datos compatible. No se debe eliminar la restricción sin definir cómo se gestionan múltiples reseñas y la puntuación agregada.

## Métricas de la prueba privada

Medir con datos reales: usuarios que completan el registro, usuarios que registran al menos una escucha, reseñas por usuario activo, búsquedas que terminan en una ficha, retorno semanal y errores de API. No publicar métricas mientras no existan mediciones.
