# Django Notes App

A full-stack notes application built with a **React** frontend and **Django REST Framework** backend, containerized with Docker and deployed via a Jenkins CI/CD pipeline.

---

## Tech Stack

| Layer       | Technology                          |
|-------------|-------------------------------------|
| Frontend    | React (served as a static build)    |
| Backend     | Django 4.1.5 + Django REST Framework |
| Database    | MySQL                               |
| Web Server  | Nginx (reverse proxy)               |
| WSGI Server | Gunicorn                            |
| Container   | Docker + Docker Compose             |
| CI/CD       | Jenkins (shared library pipeline)   |

---

## Architecture

```
Browser
  │
  ▼
Nginx (:8080)          ← reverse proxy
  │
  ▼
Django/Gunicorn (:8000) ← REST API + static files
  │
  ▼
MySQL (:3306)           ← persistent data (volume: mysql-data)
```

All three services run as Docker containers in an isolated `notes-app` Docker network managed by Docker Compose.

---

## Project Structure

```
django-notes-app/
├── api/                  # Django app — Note model, serializers, views, URLs
├── mynotes/              # React frontend source + production build
├── nginx/                # Nginx Dockerfile and default.conf (reverse proxy config)
├── notesapp/             # Django project settings, URLs, WSGI/ASGI
├── staticfiles/          # Collected Django static files
├── Dockerfile            # Backend image (Python 3.9 + Gunicorn)
├── docker-compose.yml    # Multi-service orchestration (nginx, django, mysql)
├── Jenkinsfile           # CI/CD pipeline definition
├── requirements.txt      # Python dependencies
├── Procfile              # Process declaration (for PaaS deployments)
└── .env                  # Environment variables (not committed to VCS)
```

---

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) & Docker Compose
- Git

---

## Environment Variables

Create a `.env` file in the project root before starting services:

```env
DB_NAME=test_db
DB_USER=root
DB_PASSWORD=root
DB_PORT=3306
DB_HOST=mysql
```

> `DB_HOST` must match the Docker Compose service name (`mysql`).

---

## Running with Docker Compose (Recommended)

This starts Nginx, Django, and MySQL together:

```bash
git clone https://github.com/Akashkeni/Django-Notes-App.git
cd django-notes-app

# Create the .env file (see above)

docker compose up -d --build
```

The app will be available at **http://localhost:8080**

To stop:

```bash
docker compose down
```

To stop and remove volumes (wipes the database):

```bash
docker compose down -v
```

---

## Running with Docker (standalone backend only)

```bash
docker build -t notes-app .
docker run -d -p 8000:8000 notes-app:latest
```

> Note: Running standalone skips MySQL and Nginx. The app requires a MySQL database for full functionality.

---

## Services & Ports

| Service | Container       | Host Port | Notes                        |
|---------|-----------------|-----------|------------------------------|
| Nginx   | `nginx`         | 8080      | Entry point for the app      |
| Django  | `django_cont`   | 8000      | REST API + Gunicorn           |
| MySQL   | `mysql`         | 3306      | Persistent via `mysql-data` volume |

---

## API

The backend exposes a REST API via Django REST Framework. Endpoints are defined in `api/urls.py` and serve the `Note` model:

| Field     | Type          | Description             |
|-----------|---------------|-------------------------|
| `id`      | Integer (PK)  | Auto-generated          |
| `body`    | TextField     | Note content            |
| `updated` | DateTime      | Last updated timestamp  |
| `created` | DateTime      | Creation timestamp      |

Authentication uses **Token Authentication** (`rest_framework.authentication.TokenAuthentication`).

---

## CI/CD Pipeline (Jenkins)

The `Jenkinsfile` defines a 4-stage pipeline using a Jenkins shared library (`@Library('Shared')`):

```
Code Clone  →  Code Build  →  Push to DockerHub  →  Deploy
```

| Stage           | Action                                               |
|-----------------|------------------------------------------------------|
| Code Clone      | Clones the repository from GitHub (`main` branch)   |
| Code Build      | Builds the Docker image tagged `notes-app:latest`   |
| Push to DockerHub | Pushes the image using `dockerHubCreds` credentials |
| Deploy          | Deploys the updated containers                      |

The pipeline runs on agents labeled `dev-server`.

---

## Python Dependencies

```
Django==4.1.5
djangorestframework==3.14.0
django-cors-headers==3.13.0
gunicorn==20.1.0
mysqlclient
whitenoise==6.3.0
asgiref==3.6.0
```

---

## Notes

- CORS is open (`CORS_ORIGIN_ALLOW_ALL = True`) — restrict in production.
- `DEBUG = True` in settings — set to `False` and configure `ALLOWED_HOSTS` properly for production.
- Static files are served by WhiteNoise middleware in addition to Nginx.
- Database migrations run automatically on container start via the `docker-compose.yml` command.
