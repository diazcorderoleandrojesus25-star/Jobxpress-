# Jobxpress - Plataforma de Servicios Profesionales

[![Python](https://img.shields.io/badge/Python-3.12-blue.svg)](https://www.python.org/)
[![Django](https://img.shields.io/badge/Django-5.x-green.svg)](https://www.djangoproject.com/)
[![License](https://img.shields.io/badge/License-Private-red.svg)]()

Plataforma web que conecta clientes con prestadores de servicios profesionales (plomeros, electricistas, técnicos, etc.) de manera rápida y segura.

## 📋 Tabla de Contenidos

- [Características](#-características)
- [Requisitos Previos](#-requisitos-previos)
- [Instalación Local](#-instalación-local)
- [Configuración](#-configuración)
- [Ejecución](#-ejecución)
- [Tests](#-tests)
- [Deployment con Docker](#-deployment-con-docker)
- [Variables de Entorno](#-variables-de-entorno)
- [Estructura del Proyecto](#-estructura-del-proyecto)
- [Comandos Útiles](#-comandos-útiles)
- [Desarrollo](#-desarrollo)
- [Solución de Problemas](#-solución-de-problemas)
- [Contribución](#-contribución)

## ✨ Características

### Para Clientes
- 🔍 Búsqueda de servicios por categoría y ubicación
- 📍 Integración con Google Maps para geolocalización
- ⭐ Sistema de calificaciones y reseñas
- 💬 Chat directo con prestadores
- 📅 Gestión de contrataciones y citas
- 🔔 Notificaciones en tiempo real

### Para Prestadores
- 📝 Creación de perfil profesional detallado
- 🛠️ Gestión de servicios ofrecidos
- 📊 Dashboard de ganancias y estadísticas
- 💰 Sistema de suscripciones (planes mensual/anual)
- 📱 Panel de contrataciones activas

### Para Administradores
- 👥 Gestión de usuarios (clientes, prestadores, admins)
- 📈 Dashboard administrativo con métricas
- 🔧 Configuración de categorías y servicios
- 📣 Gestión de notificaciones push
- 🗑️ Moderación de contenido

### Funcionalidades Técnicas
- ✅ Autenticación JWT con refresh tokens
- ✅ API RESTful documentada
- ✅ WebSockets para chat en tiempo real
- ✅ Upload de imágenes a Cloudinary
- ✅ Emails transaccionales con SendGrid
- ✅ Base de datos MySQL optimizada
- ✅ Cache con Redis (opcional)

## 🛠 Requisitos Previos

### Software Requerido
- **Python**: 3.10 o superior (recomendado 3.12)
- **MySQL**: 8.0+ o MariaDB 10.5+
- **Redis**: 6.0+ (opcional, para cache y WebSockets)
- **Git**: Para control de versiones

### Dependencias del Sistema
```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install python3-pip python3-venv mysql-server redis-server

# macOS (con Homebrew)
brew install python@3.12 mysql redis

# Windows
# Descargar instaladores oficiales:
# - Python: https://python.org
# - MySQL: https://mysql.com
# - Redis: https://redis.io (o usar WSL2)
```

## 📦 Instalación Local

### 1. Clonar el Repositorio
```bash
git clone <repository-url>
cd Jobxpress
```

### 2. Crear Entorno Virtual
```bash
# Linux/macOS
python3 -m venv venv
source venv/bin/activate

# Windows
python -m venv venv
venv\Scripts\activate
```

### 3. Instalar Dependencias
```bash
pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Configurar Variables de Entorno
```bash
# Copiar plantilla
cp .env.example .env

# Editar con tus credenciales
nano .env  # o usar tu editor preferido
```

### 5. Configurar Base de Datos
```bash
# Crear base de datos en MySQL
mysql -u root -p
CREATE DATABASE jobxpress CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'jobxpress'@'localhost' IDENTIFIED BY 'tu_password_seguro';
GRANT ALL PRIVILEGES ON jobxpress.* TO 'jobxpress'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

### 6. Ejecutar Migraciones
```bash
python manage.py migrate
```

### 7. Cargar Datos Iniciales (Opcional)
```bash
# Datos demo para desarrollo
python manage.py add_extra_demo_prestadores

# Superusuario admin
python manage.py createsuperuser
```

### 8. Recopilar Archivos Estáticos
```bash
python manage.py collectstatic --noinput
```

## ⚙️ Configuración

### Archivo `.env`

El proyecto utiliza variables de entorno para configuración sensible. Copia `.env.example` a `.env` y ajusta los valores:

```bash
# Ver sección "Variables de Entorno" más abajo para detalles completos
```

### Configuración de Google Maps

1. Obtén una API Key en [Google Cloud Console](https://console.cloud.google.com/)
2. Habilita las APIs:
   - Maps JavaScript API
   - Places API
   - Geocoding API
3. Agrega tu key en `.env`:
   ```bash
   GOOGLE_MAPS_API_KEY=tu_api_key_aqui
   ```

### Configuración de Email (SendGrid)

1. Crea cuenta en [SendGrid](https://sendgrid.com/)
2. Genera API Key en Settings → API Keys
3. Configura en `.env`:
   ```bash
   SENDGRID_API_KEY=SG.xxxxxxxxxxxx
   EMAIL_HOST_USER=jobxpress@tu-dominio.com
   ```

### Configuración de Cloudinary (Imágenes)

1. Crea cuenta en [Cloudinary](https://cloudinary.com/)
2. Obten credenciales del Dashboard
3. Configura en `.env`:
   ```bash
   CLOUDINARY_CLOUD_NAME=tu_cloud_name
   CLOUDINARY_API_KEY=tu_api_key
   CLOUDINARY_API_SECRET=tu_api_secret
   ```

## 🚀 Ejecución

### Servidor de Desarrollo
```bash
python manage.py runserver
```
Accede a: http://localhost:8000

### Servidor con Gunicorn (Producción Local)
```bash
gunicorn Jobxpress.wsgi:application --bind 0.0.0.0:8000 --workers 4
```

### Channels (WebSockets para Chat)
```bash
# Terminal 1: Servidor HTTP
daphne -b 0.0.0.0 -p 8001 Jobxpress.asgi:application

# Terminal 2: Worker de Channels
python manage.py runworker
```

## 🧪 Tests

### Ejecutar Todos los Tests
```bash
python manage.py test
```

### Tests con Cobertura
```bash
pip install coverage
coverage run --source='.' manage.py test
coverage report
coverage html  # Genera reporte HTML en htmlcov/
```

### Tests Específicos
```bash
# Por módulo
python manage.py test core.tests.test_auth

# Por clase
python manage.py test core.tests.test_client.ClienteTestCase

# Por método
python manage.py test core.tests.test_provider.TestContratacion.test_crear_contratacion
```

### Tests de Carga (Locust)
```bash
# Solo en desarrollo
pip install -r requirements-dev.txt
locust -f load_tests/locustfile.py --host=http://localhost:8000
```
Accede a: http://localhost:8089

## 🐳 Deployment con Docker

### Construir Imagen
```bash
docker build -t jobxpress:latest .
```

### Ejecutar con Docker Compose (Recomendado)
```bash
docker-compose up -d
```

Esto levanta:
- Aplicación Django
- MySQL
- Redis
- Nginx (reverse proxy)

### Comandos Docker Útiles
```bash
# Ver logs
docker-compose logs -f app

# Ejecutar migraciones
docker-compose exec app python manage.py migrate

# Crear superusuario
docker-compose exec app python manage.py createsuperuser

# Detener servicios
docker-compose down

# Reconstruir desde cero
docker-compose down -v && docker-compose up -d --build
```

### Variables de Entorno para Docker
Crea `docker-compose.override.yml` para desarrollo:
```yaml
version: '3.8'
services:
  app:
    environment:
      - DEBUG=True
      - LOAD_DEMO_DATA=true
```

## 🔐 Variables de Entorno

| Variable | Descripción | Valor por Defecto | Requerido |
|----------|-------------|-------------------|-----------|
| `DEBUG` | Modo debug de Django | `False` | Sí |
| `SECRET_KEY` | Clave secreta de Django | - | Sí |
| `ALLOWED_HOSTS` | Hosts permitidos | `localhost,127.0.0.1` | Sí |
| `DB_NAME` | Nombre de la base de datos | `jobxpress` | Sí |
| `DB_USER` | Usuario de MySQL | `root` | Sí |
| `DB_PASSWORD` | Contraseña de MySQL | - | Sí |
| `DB_HOST` | Host de MySQL | `localhost` | Sí |
| `DB_PORT` | Puerto de MySQL | `3306` | No |
| `REDIS_URL` | URL de Redis | `redis://localhost:6379/0` | No |
| `GOOGLE_MAPS_API_KEY` | API Key de Google Maps | - | Sí (para mapas) |
| `SENDGRID_API_KEY` | API Key de SendGrid | - | Sí (para emails) |
| `EMAIL_HOST_USER` | Email remitente | - | Sí (para emails) |
| `CLOUDINARY_CLOUD_NAME` | Cloud name de Cloudinary | - | Sí (para imágenes) |
| `CLOUDINARY_API_KEY` | API Key de Cloudinary | - | Sí (para imágenes) |
| `CLOUDINARY_API_SECRET` | API Secret de Cloudinary | - | Sí (para imágenes) |
| `FRONTEND_URL` | URL del frontend | `http://localhost:8000` | No |
| `SECURE_SSL_REDIRECT` | Redirección HTTPS | `False` (dev) / `True` (prod) | No |
| `SESSION_COOKIE_SECURE` | Cookies seguras | `False` (dev) / `True` (prod) | No |
| `CSRF_COOKIE_SECURE` | CSRF cookie segura | `False` (dev) / `True` (prod) | No |
| `LOAD_DEMO_DATA` | Cargar datos demo | `False` | No |

### Generar SECRET_KEY Segura
```python
from django.core.management.utils import get_random_secret_key
print(get_random_secret_key())
```

## 📁 Estructura del Proyecto

```
Jobxpress/
├── Jobxpress/                 # Configuración principal del proyecto
│   ├── __init__.py
│   ├── asgi.py               # ASGI config para WebSockets
│   ├── settings.py           # Configuración de Django
│   ├── urls.py               # URLs principales
│   └── wsgi.py               # WSGI config para producción
│
├── core/                      # Aplicación principal
│   ├── migrations/           # Migraciones de base de datos
│   ├── models/               # Modelos organizados por entidad
│   │   ├── __init__.py
│   │   ├── usuario.py        # Modelo Usuario
│   │   ├── cliente.py        # Modelo Cliente
│   │   ├── prestador.py      # Modelo Prestador + Servicios
│   │   ├── contratacion.py   # Modelo Contratación
│   │   ├── categoria.py      # Categorías de servicios
│   │   ├── notificacion.py   # Sistema de notificaciones
│   │   └── push_token.py     # Tokens para push notifications
│   │
│   ├── view_modules/         # Vistas organizadas por rol
│   │   ├── __init__.py
│   │   ├── common.py         # Utilitarios compartidos
│   │   ├── auth.py           # Autenticación y registro
│   │   ├── client.py         # Vistas para clientes
│   │   ├── provider.py       # Vistas para prestadores
│   │   ├── admin.py          # Vistas para administradores
│   │   └── api.py            # API endpoints
│   │
│   ├── tests/                # Tests unitarios e integración
│   │   ├── __init__.py
│   │   ├── test_auth.py
│   │   ├── test_client.py
│   │   ├── test_provider.py
│   │   ├── test_admin.py
│   │   └── test_api.py
│   │
│   ├── fixtures/             # Datos de prueba
│   │   ├── categorias.json
│   │   └── usuarios.json
│   │
│   ├── static/               # Archivos estáticos (CSS, JS, imágenes)
│   ├── templates/            # Templates HTML
│   ├── consumers.py          # WebSockets consumers
│   ├── routing.py            # WebSocket routing
│   ├── signals.py            # Django signals
│   └── utils.py              # Utilitarios generales
│
├── load_tests/               # Tests de carga con Locust
│   └── locustfile.py
│
├── templates/                # Templates globales
├── media/                    # Archivos subidos por usuarios
├── staticfiles/              # Archivos estáticos recopilados
│
├── manage.py                 # Script de gestión de Django
├── requirements.txt          # Dependencias de producción
├── requirements-dev.txt      # Dependencias de desarrollo
├── Dockerfile                # Configuración Docker
├── docker-compose.yml        # Orquestación Docker
├── entrypoint.sh             # Script de inicio del contenedor
├── gunicorn.conf.py          # Configuración de Gunicorn
├── .env.example              # Plantilla de variables de entorno
├── .gitignore                # Archivos ignorados por Git
└── README.md                 # Este archivo
```

## 🛠 Comandos Útiles

### Gestión de Base de Datos
```bash
# Crear migraciones
python manage.py makemigrations

# Aplicar migraciones
python manage.py migrate

# Mostrar SQL de migraciones
python manage.py sqlmigrate core 0001

# Resetear migraciones (cuidado!)
python manage.py migrate core zero

# Dump de datos
python manage.py dumpdata core.Usuario --format json > usuarios.json

# Load de datos
python manage.py loaddata usuarios.json
```

### Gestión de Usuarios
```bash
# Crear superusuario
python manage.py createsuperuser

# Shell de Django con acceso a modelos
python manage.py shell

# Listar todos los usuarios
python manage.py shell -c "from core.models import Usuario; print(Usuario.objects.count())"
```

### Archivos Estáticos
```bash
# Recopilar estáticos
python manage.py collectstatic --noinput

# Limpiar estáticos
rm -rf staticfiles/*
```

### Limpieza
```bash
# Eliminar archivos .pyc
find . -name "*.pyc" -delete

# Eliminar carpetas __pycache__
find . -name "__pycache__" -type d -exec rm -rf {} +

# Eliminar base de datos SQLite (si existe)
rm db.sqlite3
```

## 👩‍💻 Desarrollo

### Setup para Contribuidores
```bash
# 1. Fork y clonar
git clone https://github.com/tu-usuario/Jobxpress.git
cd Jobxpress

# 2. Crear rama para feature
git checkout -b feature/nueva-funcionalidad

# 3. Instalar dependencias de desarrollo
pip install -r requirements-dev.txt

# 4. Instalar pre-commit hooks
pre-commit install

# 5. Desarrollar y hacer commit
git add .
git commit -m "feat: descripción del cambio"

# 6. Push y crear Pull Request
git push origin feature/nueva-funcionalidad
```

### Pre-commit Hooks
El proyecto usa pre-commit para validaciones automáticas:
```yaml
# .pre-commit-config.yaml
- black (formateo de código)
- flake8 (linting)
- isort (ordenamiento de imports)
- trailing-whitespace (eliminar espacios finales)
- end-of-file-fixer (asegurar newline final)
```

Instalar:
```bash
pip install pre-commit
pre-commit install
```

### Convenciones de Código
- **Python**: PEP 8 + Black formatting
- **Imports**: Ordenados con isort
- **Nombres**: snake_case para funciones/variables, PascalCase para clases
- **Commits**: [Conventional Commits](https://www.conventionalcommits.org/)
  - `feat:` nueva funcionalidad
  - `fix:` corrección de bug
  - `docs:` documentación
  - `style:` formato (sin cambios lógicos)
  - `refactor:` refactorización
  - `test:` agregar/modificar tests
  - `chore:` mantenimiento

## 🔧 Solución de Problemas

### Error: "No module named 'MySQLdb'"
```bash
pip install mysqlclient
# O si falla en macOS:
brew install mysql
pip install mysqlclient
```

### Error: "Access denied for user"
Verifica credenciales en `.env`:
```bash
DB_USER=tu_usuario
DB_PASSWORD=tu_contraseña
DB_NAME=jobxpress
```

### Error: "Static files not found"
```bash
python manage.py collectstatic --noinput
```

### Error: "WebSocket connection failed"
1. Verifica que Daphne esté corriendo
2. Revisa configuración de Redis
3. Verifica CORS settings en `settings.py`

### Error: "Email not sending"
1. Verifica credenciales de SendGrid en `.env`
2. En desarrollo, usa console email backend:
   ```python
   EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'
   ```

### Error: Migraciones conflictivas
```bash
# Resetear migraciones de una app
python manage.py migrate core zero
rm core/migrations/0*.py
python manage.py makemigrations core
python manage.py migrate
```

## 🤝 Contribución

¡Las contribuciones son bienvenidas! Sigue estos pasos:

1. **Fork** el repositorio
2. **Crea una rama** para tu feature (`git checkout -b feature/AmazingFeature`)
3. **Commit** tus cambios (`git commit -m 'feat: Add AmazingFeature'`)
4. **Push** a la rama (`git push origin feature/AmazingFeature`)
5. **Abre un Pull Request**

### Código de Conducta
- Sé respetuoso con otros contribuidores
- Escribe tests para nuevas funcionalidades
- Documenta cambios significativos
- Sigue las convenciones de código establecidas

## 📄 Licencia

Este proyecto es propiedad privada. Todos los derechos reservados.

## 📞 Soporte

Para problemas o preguntas:
- 📧 Email: jobxpress660@gmail.com
- 🐛 Issues: [GitHub Issues](link-to-issues)
- 📖 Wiki: [Documentación Completa](link-to-wiki)

## 🙏 Agradecimientos

- [Django](https://www.djangoproject.com/) - Framework web
- [Channels](https://channels.readthedocs.io/) - WebSockets
- [Cloudinary](https://cloudinary.com/) - Hosting de imágenes
- [SendGrid](https://sendgrid.com/) - Servicio de emails
- [Google Maps Platform](https://developers.google.com/maps) - Geolocalización

---

**Hecho con ❤️ por el equipo de Jobxpress**

*Última actualización: 2025*
