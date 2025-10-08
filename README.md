# Crypto Calc

A full-stack cryptocurrency calculator application built with Django REST API backend, React/Node.js frontend, and Nginx reverse proxy in a containerized microservices architecture.

## Demo

https://github.com/user-attachments/assets/fceefa6f-57fe-42a4-9c2e-3d65da98ced8

## Architecture

This project consists of three main services:

- **Frontend**: Node.js 18 with Vite development server (port 5173)
- **Backend**: Django REST Framework API service (port 8000)
- **Nginx**: Reverse proxy server (port 80) for routing requests

## Features

- Real-time cryptocurrency calculations
- Django REST API with robust data handling
- React/Node.js frontend with hot reloading
- Microservices architecture with containerization
- Reverse proxy for API and frontend routing
- CORS-enabled API endpoints
- WebSocket support for real-time updates

## Tech Stack

**Backend:**
- Django 4.x
- Django REST Framework
- Python 3.x
- SQLite/PostgreSQL database

**Frontend:**
- Node.js 18 (Alpine Linux)
- Vite development server
- TypeScript support
- Lodash utilities

**Infrastructure:**
- Docker containerization
- Nginx reverse proxy
- Multi-container orchestration

## Getting Started

### Prerequisites

- Docker and Docker Compose
- Git
- Python 3.x (for local Django development)
- Node.js 18+ (for local frontend development)

### Installation & Setup

1. Clone the repository:
```bash
git clone https://github.com/Oliver98t/crypto_calc.git
cd crypto_calc
```

2. Build and run all services:
tested with: 
Ubuntu 24.04.3 LTS
Docker version 28.4.0, build d8eb465
Docker Compose version v2.39.2
```bash
docker compose up --build
```

3. Access the application:
   - **Main Application**: `http://localhost` (Nginx proxy)
   - **Frontend Direct**: `http://localhost:5173` (Development server)
   - **Django API**: `http://localhost/api/` (Proxied through Nginx)
   - **Django Admin**: `http://localhost/api/admin/` (If enabled)

### Service URLs

- **Nginx Proxy**: `http://localhost:80`
  - Frontend: `http://localhost/`
  - Django API: `http://localhost/api/`
- **Frontend Direct**: `http://localhost:5173`
- **Django Backend Direct**: `http://localhost:8000`

## Project Structure

```
crypto_calc/
├── crypto_calc_frontend/
│   ├── Dockerfile
│   ├── package.json
│   └── src/
├── crypto_calc_backend/        # Django project
│   ├── manage.py
│   ├── requirements.txt
│   ├── settings.py
│   └── [Django apps]
├── nginx/
│   └── default.conf
├── docker-compose.yml
└── README.md
```

## Development Workflow

### Live Development
- Frontend supports hot reloading through volume mounting
- Django API with auto-reload on code changes
- Django REST API accessible via `/api/` prefix through Nginx
- WebSocket connections supported for real-time features

### Django Development
```bash
# Django migrations (if needed)
docker compose exec crypto_calc_backend python manage.py makemigrations
docker compose exec crypto_calc_backend python manage.py migrate

# Create Django superuser
docker compose exec crypto_calc_backend python manage.py createsuperuser

# Django shell
docker compose exec crypto_calc_backend python manage.py shell

# Collect static files
docker compose exec crypto_calc_backend python manage.py collectstatic
```

### Container Management
```bash
# Start all services
docker compose up

# Rebuild and start
docker compose up --build

# Stop all services
docker compose down

# View logs
docker compose logs [service-name]
docker compose logs crypto_calc_backend  # Django logs
```

## API Routing

The Nginx reverse proxy handles request routing:

- **Frontend requests** (`/`) → `crypto_calc_frontend:5173`
- **Django API requests** (`/api/`) → `crypto_calc_backend:8000`
- **Django Admin** (`/api/admin/`) → `crypto_calc_backend:8000/admin/`

## Configuration

### Django Settings
- CORS enabled for frontend integration
- REST Framework configured for API responses
- Database migrations handled automatically
- Static files served appropriately

### Nginx Proxy Features
- CORS headers for cross-origin requests
- WebSocket upgrade support
- Request timeout handling (30s)
- Proper header forwarding to Django

### Docker Configuration
- Alpine Linux base images for smaller footprint
- Volume mounting for live development
- Service networking for inter-container communication
- Django static files handling

## Troubleshooting

### Common Issues
1. **Port conflicts**: Ensure ports 80, 5173, and 8000 are available
2. **Docker permissions**: Run with appropriate Docker permissions
3. **Django migrations**: Run migrations if database schema changes
4. **CORS issues**: Check Django CORS settings for frontend integration

### Health Checks
```bash
# Check service status
docker compose ps

# Test Django API
curl http://localhost/api/

# Check Django migrations
docker compose exec crypto_calc_backend python manage.py showmigrations

# Test nginx configuration
docker compose exec nginx nginx -t

# Check frontend build
docker compose exec crypto_calc_frontend npm run build
```

### Django Debugging
```bash
# Django logs
docker compose logs crypto_calc_backend

# Django shell for debugging
docker compose exec crypto_calc_backend python manage.py shell

# Check Django settings
docker compose exec crypto_calc_backend python manage.py diffsettings
```
