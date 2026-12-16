# MeloBoxd — aplicación web musical + API REST

MeloBoxd es una aplicación web de catálogo, escucha, historial y reseñas musicales. Esta versión conserva la aplicación Django existente y añade una API REST versionada para que clientes HTTP y, en el futuro, aplicaciones móviles puedan consumir el mismo backend.

## Tecnologías

- Python y Django 5.2
- Django REST Framework
- MySQL como base de datos principal
- JWT mediante SimpleJWT
- django-filter para filtros
- drf-spectacular para documentación OpenAPI/Swagger
- Pillow para validación y procesamiento de imágenes

## Inicio rápido

Consulta `GUIA_MELODIA_EVALUACION_3.md` para la configuración de la aplicación web y `API_Meloboxd.md` para instalación, autenticación JWT, endpoints, carga de portadas y pruebas de la API.

```powershell
python -m pip install -r requirements.txt
$env:DB_ENGINE="mysql"
$env:DB_NAME="melodia_db"
$env:DB_USER="root"
$env:DB_PASSWORD="TU_CLAVE"
$env:DB_HOST="127.0.0.1"
$env:DB_PORT="3306"
python manage.py check
python manage.py migrate
python manage.py runserver
```

- Aplicación web: `http://127.0.0.1:8000/`
- Administración: `http://127.0.0.1:8000/admin/`
- API v1: `http://127.0.0.1:8000/api/v1/`
- Swagger: `http://127.0.0.1:8000/api/docs/`

## Importante

- El proyecto está configurado para desarrollo local y evaluación. No debe publicarse en producción sin endurecer configuración, secretos, HTTPS, almacenamiento de archivos, monitoreo y pruebas adicionales.
- Haz respaldo de MySQL antes de ejecutar migraciones en una base con datos existentes.
- No subas `.venv`, `.env`, tokens ni claves al repositorio.
