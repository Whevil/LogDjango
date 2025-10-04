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


## Ejemplo de consola ejecutando programa


PS C:\ProyUsuario> dir


    Directorio: C:\ProyUsuario


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       3/10/2025  2:52 p. m.                Log


PS C:\ProyUsuario> cd log
PS C:\ProyUsuario\log> .\.venv\Scripts\Activate
(.venv) PS C:\ProyUsuario\log> cd .\loginProject\
(.venv) PS C:\ProyUsuario\log\loginProject> dir


    Directorio: C:\ProyUsuario\log\loginProject


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----       3/10/2025  1:22 p. m.                accounts
d-----       3/10/2025  1:18 p. m.                loginProject
-a----       3/10/2025  1:18 p. m.            690 manage.py


(.venv) PS C:\ProyUsuario\log\loginProject> python .\manage.py runserver
Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).
October 03, 2025 - 19:20:54
Django version 5.2.7, using settings 'loginProject.settings'
Starting development server at http://127.0.0.1:8000/
Quit the server with CTRL-BREAK.

WARNING: This is a development server. Do not use it in a production setting. Use a production WSGI or 
ASGI server instead.
For more information on production servers see: https://docs.djangoproject.com/en/5.2/howto/deployment/
