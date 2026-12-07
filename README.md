# Sistema Escolar — Backend

API REST del Sistema Escolar hecha con **Django REST Framework**. Proyecto final de Desarrollo de Aplicaciones Web (BUAP, FCC).

- **API en producción:** https://sistema-escolar-backend-j7tq.onrender.com
- **Frontend en producción:** https://app-escolar-frontend-eta.vercel.app
- **Repositorio del frontend:** https://github.com/AnnaYCG99/app-escolar-frontend

> Está en el plan gratuito de Render: la primera petición puede tardar alrededor de 1 minuto.

## Credenciales de prueba

| Rol | Correo | Contraseña |
|---|---|---|
| Administrador | `admin_prueba@buap.mx` | `123456789` |
| Maestro | `maestro_prueba@buap.mx` | `987654321` |
| Alumno | `alumno_prueba@alumno.buap.mx` | `0123456789` |

## Ejecutar en local

Requisitos: Python 3.12 y XAMPP (MySQL).

1. Encender MySQL en XAMPP y crear la base `sistema_escolar_db` en phpMyAdmin.
2. En la carpeta del proyecto:

```powershell
python -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

La API queda en http://127.0.0.1:8000

## Despliegue

- **Base de datos:** PostgreSQL en Neon.
- **Backend:** Render. Build Command `bash build.sh`, Start Command `gunicorn sistema_escolar_backend.wsgi:application`.
- **Variables de entorno** (configuradas en Render, no en el repositorio): `SECRET_KEY`, `DATABASE_URL`, `DEBUG=False`, `CORS_ALLOWED_ORIGINS`.

## Uso de inteligencia artificial

Se utilizó **Claude (Anthropic)** como apoyo para completar la edición y eliminación de alumnos siguiendo el patrón de maestros visto en clase, depurar errores, configurar el despliegue y confirmar resultados esperados. La base del proyecto sigue las guías del curso. Todo el código fue revisado y probado por el equipo.

## Equipo

- Dulce María Hernández Cervantes
- Anna Yuruen Centeno Gámez
- Samuel Naranjo Madrigal