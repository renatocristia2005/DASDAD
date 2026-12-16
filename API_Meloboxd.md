# MeloBoxd API v1 — MVP inicial

API REST del MVP de MeloBoxd. Esta capa evoluciona el proyecto Django existente; no crea un backend paralelo.

## Alcance disponible en esta versión

- Catálogo público de artistas, álbumes y canciones.
- Escritura del catálogo reservada a usuarios staff.
- Registro de cuentas desde la API y creación transaccional del perfil `Cliente`.
- Autenticación JWT con access y refresh tokens.
- Consulta del perfil autenticado.
- Diario personal de reseñas del usuario autenticado.
- Reseñas públicas; creación para clientes autenticados y modificación/eliminación solo por su propietario.
- Búsqueda, filtros, ordenamiento y paginación.
- Carga de portadas con validación de imagen y límite de 5 MB.
- Documentación OpenAPI y Swagger.

## Requisitos y ejecución

Python 3.11 o superior recomendado, MySQL/MariaDB y dependencias de `requirements.txt`.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Configura las variables `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` y `DJANGO_SECRET_KEY`. Para pruebas locales aisladas puedes usar SQLite:

```powershell
$env:DB_ENGINE = "sqlite"
python manage.py migrate
python manage.py test mainApp
python manage.py runserver
```

No uses SQLite como sustituto de la validación final en MySQL/MariaDB.

## Rutas

| Método | Ruta | Función |
|---|---|---|
| POST | `/api/v1/auth/register/` | Registrar cuenta y perfil de cliente |
| POST | `/api/v1/auth/token/` | Obtener JWT |
| POST | `/api/v1/auth/token/refresh/` | Renovar access token |
| POST | `/api/v1/auth/token/verify/` | Verificar token |
| GET | `/api/v1/auth/me/` | Perfil actual |
| GET | `/api/v1/me/diary/` | Diario del usuario actual |
| GET/POST | `/api/v1/artists/` | Listar / crear artista (POST staff) |
| GET/PATCH/PUT/DELETE | `/api/v1/artists/{id}/` | Consultar / administrar artista (escritura staff) |
| GET/POST | `/api/v1/albums/` | Listar / crear álbum (POST staff) |
| GET/PATCH/PUT/DELETE | `/api/v1/albums/{id}/` | Consultar / administrar álbum (escritura staff) |
| GET/POST | `/api/v1/tracks/` | Listar / crear canción (POST staff) |
| GET/PATCH/PUT/DELETE | `/api/v1/tracks/{id}/` | Consultar / administrar canción (escritura staff) |
| GET/POST | `/api/v1/reviews/` | Consultar reseñas / crear reseña autenticado |
| GET/PATCH/PUT/DELETE | `/api/v1/reviews/{id}/` | Gestionar reseña propia |
| GET | `/api/docs/` | Swagger UI |
| GET | `/api/schema/` | Esquema OpenAPI |

## Autenticación

1. Registrar cuenta en `/api/v1/auth/register/` con `username`, `email`, `password` y `password_confirmacion`.
2. Enviar usuario y contraseña a `/api/v1/auth/token/`.
3. Enviar `Authorization: Bearer <access>` en rutas privadas.
4. Renovar el access token con el refresh token en `/api/v1/auth/token/refresh/`.

## Búsqueda y filtros

Ejemplos:

- `/api/v1/albums/?search=radiohead`
- `/api/v1/albums/?artista=2&anio=1997`
- `/api/v1/albums/?ordering=-anio`
- `/api/v1/tracks/?album=4&search=paranoid`
- `/api/v1/reviews/?album=4&ordering=-fecha_creacion`
- `/api/v1/me/diary/?ordering=-fecha_escucha`

La respuesta de listas usa paginación con `count`, `next`, `previous` y `results`.

## Pruebas

```powershell
$env:DB_ENGINE = "sqlite"
python manage.py test mainApp
```

Las pruebas cubren la web preexistente y la API. Antes de publicar, ejecutar también pruebas en MySQL/MariaDB, revisar migraciones, probar cargas de imágenes y realizar pruebas de seguridad en un entorno autorizado.

## Límites conocidos del MVP

- El modelo heredado permite una reseña por usuario y álbum; todavía no permite registrar múltiples escuchas del mismo álbum como entradas independientes de diario.
- La valoración y reseña de canciones individuales aún no está implementada.
- Las relaciones entre películas, series, videojuegos y bandas sonoras aún no están implementadas.
- No hay todavía seguimiento social, comentarios, listas colaborativas ni recomendaciones.
- El registro de usuario es básico; falta política de verificación de correo, recuperación de contraseña y controles antiabuso adicionales.
- La configuración de producción requiere HTTPS, almacenamiento de medios seguro, backups, monitorización, política de privacidad y revisión de despliegue.

Esta versión no debe presentarse como lista para producción ni como garantía de seguridad. Es una base de MVP para pruebas controladas.
