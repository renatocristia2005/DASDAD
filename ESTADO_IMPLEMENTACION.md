# Estado de implementación de MeloBoxd

## En esta iteración

- Se conserva el proyecto Django original.
- Se añade API REST versionada bajo `/api/v1/`.
- Se implementa registro por API con validación de contraseña y creación transaccional del perfil Cliente.
- Se implementan tokens JWT y consulta del usuario autenticado.
- Se añade el endpoint de diario personal, limitado al propietario.
- Se mantienen endpoints de artistas, álbumes, canciones y reseñas.
- Se mantienen permisos de escritura de catálogo para staff y permisos de propietario para reseñas.
- Se añade cobertura de pruebas para registro y diario; las pruebas API se importan desde `tests.py` para que Django las descubra con `test mainApp`.
- Se documentan endpoints, instalación, filtros, autenticación y alcance del MVP.
- Se añade `.env.example` sin credenciales reales y definición de producto del MVP.

## Verificación realizada

- `python -m compileall -q config mainApp manage.py`: correcto (compilación sintáctica).
- No fue posible ejecutar `manage.py check` ni las pruebas: el entorno de trabajo no tiene Django/DRF instalados y no dispone de acceso a internet para instalarlos.
- Por tanto, no se afirma que la API esté verificada en ejecución ni que las pruebas pasen.

## Pendientes antes de una prueba con usuarios

1. Instalar dependencias y ejecutar `python manage.py check`.
2. Ejecutar todas las pruebas con SQLite y MySQL/MariaDB.
3. Corregir cualquier fallo de integración detectado.
4. Resolver el modelo de diario: actualmente existe una reseña por usuario/álbum, no múltiples escuchas.
5. Añadir pruebas de carga de imágenes, límites, errores, filtros y permisos en cada endpoint.
6. Verificar backups, configuración HTTPS, secretos, logs y recuperación de errores en entorno de staging.
7. Probar manualmente desde Postman/Bruno o clientes equivalentes.

## No incluido todavía

Reseñas individuales de canciones, seguimiento social, listas colaborativas, comentarios, recomendaciones y relaciones entre películas/series/videojuegos y bandas sonoras.

Esta entrega es una iteración de desarrollo para validación técnica, no una versión de producción ni una garantía de seguridad.
