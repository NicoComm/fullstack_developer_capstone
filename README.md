# Concesionarias de autos: aplicación full stack con microservicios

Aplicación web para buscar concesionarias de autos, leer reseñas y escribir las propias. Cada reseña se clasifica automáticamente como positiva, negativa o neutral.

Es el proyecto final del curso full stack de IBM. Parte de una [plantilla de IBM](https://github.com/ibm-developer-skills-network/xrwvm-fullstack_developer_capstone), sobre la que se completó la funcionalidad.

## Tecnologías

| Parte | Tecnologías |
|---|---|
| Frontend | React 18, React Router, Bootstrap |
| Servidor principal | Python, Django, Gunicorn |
| API de concesionarias y reseñas | Node.js, Express, Mongoose |
| Análisis de sentimiento | Python, Flask, NLTK (VADER) |
| Bases de datos | SQLite (usuarios y autos), MongoDB (concesionarias y reseñas) |
| Despliegue y CI | Docker, Docker Compose, Kubernetes, GitHub Actions |

## Cómo se conecta todo

```mermaid
flowchart LR
    U[Navegador<br/>React] -->|/djangoapp/...| D[Django<br/>puerto 8000]
    D --> S[(SQLite<br/>usuarios y autos)]
    D -->|HTTP / JSON| N[API Node + Express<br/>puerto 3030]
    N --> M[(MongoDB<br/>concesionarias y reseñas)]
    D -->|HTTP / JSON| F[Flask + NLTK<br/>puerto 5050]
```

El navegador solo habla con Django. Django resuelve lo que tiene en su base de datos y pide el resto a los otros dos servicios.

**Ejemplo: ver las reseñas de una concesionaria**

1. React pide `/djangoapp/reviews/dealer/1` a Django.
2. Django pide las reseñas a Node (`/fetchReviews/dealer/1`), que las lee de MongoDB.
3. Por cada reseña, Django envía el texto a Flask (`/analyze/<texto>`).
4. Django agrega el sentimiento a cada reseña y devuelve el resultado a React.

## Cómo funciona cada parte

### Frontend (`server/frontend`)

- `src/`: aplicación React. `App.js` define las rutas `/login`, `/register`, `/dealers`, `/dealer/:id` y `/postreview/:id`.
- `static/`: páginas HTML fijas (inicio, nosotros y contacto).
- Django sirve la versión compilada de React (`build/`), así que ambos comparten dirección.
- El nombre del usuario conectado se guarda en `sessionStorage` para adaptar el menú.

### Servidor principal (`server/djangoproj` y `server/djangoapp`)

- `djangoproj/`: configuración y rutas generales.
- `djangoapp/views.py`: registro, inicio de sesión, autos, concesionarias y reseñas.
- `djangoapp/restapis.py`: llamadas HTTP a los servicios de Node y Flask.
- `djangoapp/models.py`: marcas (`CarMake`) y modelos (`CarModel`). Una marca tiene muchos modelos.
- `djangoapp/populate.py`: carga autos de ejemplo la primera vez que se piden.

| Ruta (con prefijo `/djangoapp/`) | Qué hace |
|---|---|
| `register`, `login`, `logout` | Cuentas de usuario |
| `get_cars` | Lista marcas y modelos |
| `get_dealers/` y `get_dealers/<estado>` | Lista concesionarias |
| `dealer/<id>` | Detalle de una concesionaria |
| `reviews/dealer/<id>` | Reseñas con su sentimiento |
| `add_review` | Publica una reseña (requiere sesión) |

### API de datos (`server/database`)

Servicio Express que lee y escribe en MongoDB. Al arrancar, borra las colecciones y vuelve a cargar los datos de `data/`, por lo que las reseñas nuevas se pierden al reiniciarlo.

| Ruta | Qué hace |
|---|---|
| `GET /fetchDealers` | Todas las concesionarias |
| `GET /fetchDealers/:id` | Una concesionaria |
| `GET /fetchReviews` | Todas las reseñas |
| `GET /fetchReviews/dealer/:id` | Reseñas de una concesionaria |
| `POST /insert_review` | Guarda una reseña |

### Análisis de sentimiento (`server/djangoapp/microservices`)

Servicio Flask con una ruta principal, `GET /analyze/<texto>`. Usa VADER, de NLTK, y responde, por ejemplo, `{"sentiment": "positive"}`. VADER está pensado para textos en inglés.

### Despliegue y CI

- `server/Dockerfile`: imagen de Django con Gunicorn. `entrypoint.sh` aplica las migraciones y reúne los archivos estáticos al iniciar.
- `server/database/docker-compose.yml`: levanta MongoDB y la API de Node.
- `server/deployment.yaml`: despliegue de Django en Kubernetes. La imagen apunta al registro del laboratorio de IBM.
- `.github/workflows/main.yml`: revisa el código con flake8 (Python) y JSHint (JavaScript) en cada push y pull request.

## Ejecutarlo en local

Requisitos: Python 3.12 o superior, Node.js y Docker. Los comandos son para PowerShell y parten de la raíz del repositorio. Usa una terminal para cada servicio.

**1. MongoDB y API de Node**

```powershell
cd server/database
docker build . -t nodeapp
docker compose up
```

**2. Análisis de sentimiento**

```powershell
cd server/djangoapp/microservices
python -m venv venv
venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:NLTK_DATA = "$PWD"
python -m flask run --port 5050
```

`NLTK_DATA` indica dónde está el diccionario de VADER incluido en el repositorio.

**3. Frontend y Django**

```powershell
cd server/frontend
npm install
npm run build
cd ..
python -m venv venv
venv\Scripts\Activate.ps1
pip install -r requirements.txt
$env:backend_url = "http://localhost:3030"
$env:sentiment_analyzer_url = "http://localhost:5050"
python manage.py migrate
python manage.py runserver
```

Abre <http://localhost:8000>. Las dos variables son necesarias porque `server/djangoapp/.env` apunta a los servidores del curso. Para entrar a `/admin`, crea antes un usuario con `python manage.py createsuperuser`.

## Limitaciones conocidas

- El filtro de concesionarias por estado devuelve todas: en `server/database/app.js` la ruta `/fetchDealers` está definida dos veces y siempre responde la primera, que no filtra.
- `logout` borra el usuario en el navegador, pero no cierra la sesión en Django.
- Si el servicio de sentimiento no responde, falla la carga de las reseñas.
- La configuración es de desarrollo (`DEBUG = True`, clave secreta en el código y sin protección CSRF). No está lista para producción.
