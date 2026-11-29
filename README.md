# Proyecto Final Sistemas Operativos - Corte 3

Despliegue de una aplicación web en dos nubes: **frontend en AWS (EC2 + Nginx)** y **backend + PostgreSQL en Azure (Docker Compose)**, integrados por HTTPS.

**Integrantes:** Jose Manuel Castro Méndez y Alejandro Arroyave Grisales
**Docente:** Cristian David Gutiérrez Bedoya

## URLs
| Componente | URL |
|---|---|
| Frontend (AWS EC2) | https://alejo.scaleautomatization.tech |
| API (Azure VM) | https://api-alejo.scaleautomatization.tech/api/sistemas |
| Imagen Docker Hub | https://hub.docker.com/r/jose0612/so-backend (etiqueta `1.0`) |

## Arquitectura
```
Navegador --HTTPS--> Nginx (EC2, AWS)        sirve /var/www/alejo
Navegador --HTTPS--> Nginx (VM, Azure) --> backend:8000 (Docker) --> db (Docker, sin puertos públicos)
```
- El navegador descarga la página desde AWS y luego pide los datos directamente a la API en Azure.
- La API acepta solo el origen del frontend (CORS, variable `ORIGEN_PERMITIDO`).
- La base de datos no publica ningún puerto; solo el backend llega a ella por la red interna de Compose.

## Estructura del repositorio
```
backend/      app.py, requirements.txt, Dockerfile, .env.example
frontend/     index.html y config.js (URL de la API)
db/           init.sql (se ejecuta al crear el volumen)
nginx/        alejo.conf (EC2) y api-alejo.conf (Azure)
compose.yaml  servicios db y backend
```

## Despliegue del backend (Azure VM, Ubuntu 24.04)
1. Instalar Docker y clonar el repositorio:
   ```bash
   curl -fsSL https://get.docker.com | sudo sh
   sudo usermod -aG docker $USER   # cerrar sesión y volver a entrar
   git clone https://github.com/jose-0612/so_finalProyect.git
   cd so_finalProyect
   ```
2. Construir y publicar la imagen:
   ```bash
   docker login
   docker build -t jose0612/so-backend:1.0 backend/
   docker push jose0612/so-backend:1.0
   ```
3. Crear el archivo `.env` en la raíz (nunca se sube a GitHub; usar `backend/.env.example` como guía):
   ```
   POSTGRES_USER=so
   POSTGRES_PASSWORD=<clave>
   POSTGRES_DB=so
   DATABASE_URL=postgresql://so:<clave>@db:5432/so
   ORIGEN_PERMITIDO=https://alejo.scaleautomatization.tech
   ```
4. Levantar los servicios y probar:
   ```bash
   docker compose up -d
   docker compose ps
   curl http://127.0.0.1:8000/api/sistemas
   ```
5. Nginx como proxy inverso con HTTPS:
   ```bash
   sudo apt install -y nginx certbot python3-certbot-nginx
   sudo cp nginx/api-alejo.conf /etc/nginx/sites-available/api-alejo
   sudo ln -s /etc/nginx/sites-available/api-alejo /etc/nginx/sites-enabled/
   sudo rm /etc/nginx/sites-enabled/default
   sudo nginx -t && sudo systemctl reload nginx
   sudo certbot --nginx -d api-alejo.scaleautomatization.tech
   ```
   Puertos abiertos en el grupo de seguridad de Azure: 22, 80 y 443.

## Despliegue del frontend (AWS EC2, Ubuntu)
```bash
sudo apt update && sudo apt install -y nginx git certbot python3-certbot-nginx
git clone https://github.com/jose-0612/so_finalProyect.git
cd so_finalProyect
# frontend/config.js debe tener: https://api-alejo.scaleautomatization.tech
sudo mkdir -p /var/www/alejo
sudo cp -r frontend/* /var/www/alejo/
sudo cp nginx/alejo.conf /etc/nginx/sites-available/alejo
sudo ln -s /etc/nginx/sites-available/alejo /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo nginx -t && sudo systemctl reload nginx
sudo certbot --nginx -d alejo.scaleautomatization.tech
```
Puertos abiertos en el Security Group de AWS: 22, 80 y 443.

## Variables de entorno
| Variable | Uso |
|---|---|
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | Credenciales de PostgreSQL (servicio `db`) |
| `DATABASE_URL` | Cadena de conexión del backend; el host es el nombre del servicio (`db`) |
| `ORIGEN_PERMITIDO` | URL exacta del frontend (sin `/` final) autorizada por CORS |

## Notas
- `init.sql` solo se ejecuta cuando el volumen de la base de datos está vacío. Para reiniciarlo: `docker compose down -v`.
- Si se cambia el `.env`, recrear el backend: `docker compose up -d --force-recreate backend`.
- Los certificados de Let's Encrypt se renuevan automáticamente con certbot.
