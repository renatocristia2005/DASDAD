# Aviso: guía de la evaluación anterior

Este archivo corresponde a la versión anterior de Melodía. Para la tercera evaluación, sus nuevos roles y la configuración actual, usa GUIA_MELODIA_EVALUACION_3.md, que está junto a la carpeta del proyecto.

# Guía para defender Melodía Django

## Explicación de 30 segundos

“Mi proyecto se llama Melodía Django y es un catálogo musical. Uso Django para la lógica del servidor, modelos para representar los datos y templates HTML con Bootstrap 5 para la interfaz. Tiene tres modelos: Artista, Álbum y Canción. Un artista puede tener varios álbumes y un álbum puede tener varias canciones; esas relaciones se representan con `ForeignKey`. Las portadas se suben con `ImageField` y se almacenan bajo `media/portadas/`. Los formularios validan los datos y las vistas procesan las operaciones de crear, leer, actualizar y eliminar.”

## Estructura y responsabilidad de cada archivo

- `manage.py`: permite ejecutar comandos administrativos de Django.
- `config/settings.py`: aplicaciones instaladas, base de datos, idioma, zona horaria, archivos estáticos y multimedia.
- `config/urls.py`: rutas generales; incluye las rutas de `mainApp` y, en desarrollo, sirve archivos multimedia.
- `mainApp/models.py`: define Artista, Album y Cancion; Django deriva de aquí la estructura de las tablas.
- `mainApp/forms.py`: define `ModelForm` para álbumes y canciones; especifica campos, widgets de Bootstrap y una validación para no repetir número de pista en el mismo álbum.
- `mainApp/views.py`: recibe solicitudes, valida formularios, consulta modelos y devuelve templates o redirecciones.
- `mainApp/urls.py`: conecta cada URL con su vista.
- `mainApp/admin.py`: registra los modelos para administrarlos desde `/admin/`.
- `templates/mainApp/`: páginas HTML que muestran datos y formularios.
- `media/portadas/`: imágenes subidas por el usuario en desarrollo local.
- `db.sqlite3`: base de datos local que aparece después de ejecutar las migraciones, si se usa SQLite.

## Modelos y relaciones

### Artista

Guarda nombre, género musical, país y biografía. `nombre` es único para evitar registrar dos artistas con exactamente el mismo nombre. `__str__` devuelve un nombre legible en el panel de administración.

### Album

Guarda título, año, portada y un `ForeignKey` hacia `Artista`. Eso implementa la relación uno a muchos: un artista puede estar asociado a varios álbumes; cada álbum apunta a un artista.

### Cancion

Guarda título, número de pista y duración en segundos, y contiene un `ForeignKey` hacia `Album`. Un álbum puede tener varias canciones. El número de pista debe ser único dentro del mismo álbum.

### ¿Qué significa `on_delete`?

En Artista → Álbum se usa `PROTECT`: Django impide eliminar un artista si todavía tiene álbumes relacionados; primero hay que resolver esa relación. En Álbum → Canción se usa `CASCADE`: si se elimina el álbum, también se eliminan sus canciones. Esta decisión está explicada en la confirmación de eliminación de la interfaz.

## Interrogación: preguntas y respuestas

**1. ¿Cómo se llama tu proyecto?**

MelodiaDjango a nivel de carpeta del proyecto, con el paquete de configuración llamado `config`.

**2. ¿Cómo se llama tu aplicación?**

`mainApp`. El proyecto puede contener varias aplicaciones; esta contiene la lógica del catálogo musical.

**3. ¿Qué carpetas usas para templates, archivos estáticos e imágenes?**

`templates/mainApp` para HTML, `static` para recursos estáticos propios y `media/portadas` para imágenes que sube el usuario.

**4. ¿Dónde defines las tablas?**

En `mainApp/models.py`, mediante clases que heredan de `models.Model`.

**5. ¿Qué es una migración?**

Es un archivo que describe cambios en la estructura de los modelos para que Django pueda aplicarlos a la base de datos.

**6. ¿Cuál es la diferencia entre `makemigrations` y `migrate`?**

`makemigrations` genera el archivo con los cambios detectados. `migrate` ejecuta esos cambios en la base de datos.

**7. ¿Para qué sirve `ForeignKey`?**

Para relacionar un registro con otro modelo. Por ejemplo, `Album.artista` apunta al artista dueño del álbum y `Cancion.album` apunta al álbum de esa canción.

**8. ¿Qué diferencia hay entre `ImageField` y `CharField`?**

`ImageField` gestiona una referencia a una imagen subida y necesita Pillow; `CharField` guarda texto corto, como un título.

**9. ¿Qué hace `upload_to='portadas'`?**

Indica la subcarpeta de `MEDIA_ROOT` donde Django guardará los archivos subidos. En este proyecto las imágenes quedan dentro de `media/portadas/`.

**10. ¿Qué diferencia hay entre `MEDIA_URL` y `MEDIA_ROOT`?**

`MEDIA_ROOT` es la ruta física del disco. `MEDIA_URL` es la ruta URL usada para acceder a esos archivos en desarrollo.

**11. ¿Qué hace `ModelForm`?**

Crea un formulario basado en un modelo. Reutiliza sus campos y validaciones; así se puede capturar información y guardarla con `form.save()`.

**12. ¿Por qué en el formulario del álbum pasamos `request.FILES`?**

Porque `request.POST` contiene los campos de texto, mientras que el archivo de imagen llega a través de `request.FILES`.

**13. ¿Para qué sirve `enctype='multipart/form-data'`?**

Permite que el navegador envíe archivos al servidor cuando se manda el formulario.

**14. ¿Qué hace `get_object_or_404`?**

Busca un objeto y, si no existe, devuelve una respuesta HTTP 404 en lugar de continuar con un objeto inexistente.

**15. ¿Qué hace una vista?**

Procesa la solicitud, consulta o modifica datos y devuelve una respuesta, por ejemplo renderizar una plantilla o redirigir a otra URL.

**16. ¿Qué hace `render`?**

Combina un template HTML con datos enviados en un diccionario y devuelve la página como respuesta.

**17. ¿Qué hace `redirect`?**

Envía al navegador hacia otra ruta. Aquí se usa después de guardar o eliminar para evitar volver a enviar el formulario al refrescar la página.

**18. ¿Por qué los formularios usan `{% csrf_token %}`?**

Para incluir el token de protección CSRF que Django verifica en formularios POST.

**19. ¿Para qué sirve `admin.py`?**

Registra los modelos en el panel `/admin/`, donde un usuario administrador puede crear, consultar, modificar y eliminar registros.

**20. ¿Para qué sirve Bootstrap 5?**

Es un framework CSS/JavaScript que ayuda a construir una interfaz adaptable sin escribir todos los estilos desde cero. En los templates se incorpora mediante CDN.

**21. ¿Qué hace `__str__`?**

Define la representación legible de un objeto; por ejemplo, Django muestra el nombre del artista en listas y selectores.

**22. ¿Qué hace `select_related`?**

Optimiza consultas cuando se accede a relaciones tipo clave foránea. En el catálogo sirve para recuperar el artista junto con el álbum en menos consultas.

**23. ¿Qué hace `prefetch_related`?**

Ayuda a cargar relaciones de uno a muchos, como las canciones de cada álbum, reduciendo consultas repetitivas.

**24. ¿Qué significa CRUD?**

Create, Read, Update, Delete: crear, leer/consultar, actualizar y eliminar.

**25. ¿Por qué una canción tiene duración en segundos?**

Para guardar un número simple y validar que sea positivo. La propiedad `duracion_formateada` convierte, por ejemplo, 225 segundos en `3:45` para mostrarlo.

**26. ¿Por qué se pide primero crear un artista desde Admin?**

Porque un álbum necesita seleccionar un artista existente; la relación `ForeignKey` exige que apunte a un registro válido.

**27. ¿Qué pasa al eliminar un álbum?**

Por `on_delete=models.CASCADE` se eliminan también las canciones relacionadas. La interfaz lo informa antes de confirmar.

**28. ¿Qué base de datos ocupa tu configuración inicial?**

SQLite, para ejecutar y estudiar el proyecto en local sin instalar un servidor aparte. La configuración se puede cambiar a MySQL con las variables que documenta el README si la evaluación lo exige.

## Secuencia de comandos que debes saber de memoria

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install django pillow
django-admin startproject config .
python manage.py startapp mainApp
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

- `django-admin startproject`: genera la estructura del proyecto.
- `startapp`: crea la estructura de una aplicación Django.
- `makemigrations`: crea archivos de migración basados en `models.py`.
- `migrate`: aplica las migraciones.
- `createsuperuser`: permite entrar al panel de administración.
- `runserver`: inicia el servidor de desarrollo, por defecto en `http://127.0.0.1:8000/`.

**Consejo para la interrogación:** no memorices solo la definición. Explica un ejemplo de tu proyecto: `Album.artista` conecta cada álbum con un artista, y `Cancion.album` conecta cada canción con su álbum.

