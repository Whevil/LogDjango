# Proyecto Django con MySQL

## Requisitos
- Python 3.13.7
- MySQL 8.0.43
- Entorno virtual

## Pasos de instalación
1. Clonar el repo
2. Crear base de datos:
   CREATE DATABASE basedatos_login;
3. Crear entorno virtual e instalar dependencias:
   pip install -r requirements.txt
4. Aplicar migraciones:
   python manage.py migrate
5. Crear superusuario:
   python manage.py createsuperuser
