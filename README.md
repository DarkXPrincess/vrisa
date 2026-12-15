# VriSA · Calidad del aire

Permite registrar instituciones y estaciones de monitoreo para gestionar la vigilancia de la calidad del aire.

**Tecnologías** · Python 3.10+, Django, PostgreSQL 16, PostGIS y Docker Compose.

## Cómo ejecutarlo

Con un entorno virtual activo y Docker en ejecución, inicia la base y espera a que acepte conexiones antes de migrar.

~~~sh
cd db_vrisa+app
python -m pip install -r requirements.txt
docker compose up -d
python manage.py migrate
python manage.py runserver
~~~

Abre [VriSA](http://127.0.0.1:8000/). La captura muestra la plantilla sin conexión a la base. [Guía de instalación](db_vrisa+app/README.md)

## Captura

![Portada de VriSA renderizada desde la plantilla de inicio](captura.png)
