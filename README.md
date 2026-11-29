# Trabajo final · Corte 3 · Sistemas Operativos 103027

Código base. No hay que programar nada: hay que desplegarlo y conectarlo. El enunciado completo está en el documento del trabajo final.

```
frontend/          Parte 1 · AWS EC2 con Nginx (sin Docker)
  index.html       página que muestra la tabla
  config.js        ← aquí va la URL de tu API
backend/           Parte 2 · Azure con Docker
  app.py           API en Flask con 2 endpoints
  requirements.txt dependencias
  .env.example     variables que necesita (cópialo a .env)
db/
  init.sql         crea la tabla y carga los datos
```

Endpoints de la API:

| Ruta | Responde |
|---|---|
| `GET /api/salud` | `{"estado": "ok"}` si la base de datos contesta |
| `GET /api/sistemas` | la lista de sistemas operativos guardada en la base de datos |

Lo que te toca escribir a ti: el `Dockerfile` del backend, el `compose.yaml` de Azure y la configuración de Nginx de cada servidor.

## Cómo levantarlo en local

Sirve para probar que todo funciona antes de desplegar. Necesitas Docker y Python 3.10+. Abre tres terminales, todas en la raíz del proyecto.

**1. Base de datos (terminal 1)**

```bash
docker run --rm --name so-db -p 5432:5432 \
  -e POSTGRES_USER=so -e POSTGRES_PASSWORD=so -e POSTGRES_DB=so \
  -v "$PWD/db/init.sql:/docker-entrypoint-initdb.d/init.sql:ro" \
  postgres:16
```

`init.sql` crea la tabla y carga los datos al arrancar. Como el contenedor no usa volumen, cada vez que lo reinicias empieza desde cero.

**2. Backend (terminal 2)**

```bash
cd backend
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt

export DATABASE_URL=postgresql://so:so@localhost:5432/so
export ORIGEN_PERMITIDO=http://localhost:8080
flask --app app run --port 8000
```

Comprueba que responde:

```bash
curl http://localhost:8000/api/salud      # {"estado":"ok"}
curl http://localhost:8000/api/sistemas   # lista de sistemas operativos
```

Flask no lee el archivo `.env` por sí solo, por eso en local se usan `export`.

**3. Frontend (terminal 3)**

Cambia temporalmente `frontend/config.js` para que apunte a tu API local:

```js
const API_URL = "http://localhost:8000";
```

Y sírvelo:

```bash
cd frontend
python3 -m http.server 8080
```

Abre http://localhost:8080: debe aparecer la tabla. Si sale vacía, abre la consola del navegador (F12). Un error de CORS significa que `ORIGEN_PERMITIDO` no coincide exactamente con `http://localhost:8080`.

Antes de desplegar, vuelve a poner en `config.js` la URL pública de tu backend en Azure.

Para apagar todo: `Ctrl+C` en cada terminal. El contenedor de Postgres se borra solo (`--rm`).

---

# Entrega · Jose Manuel Castro Méndez y Alejandro Arroyave Grisales

- **Frontend:** https://alejo.scaleautomatization.tech (AWS EC2)
- **API:** https://api-alejo.scaleautomatization.tech (Azure)
- **Imagen:** https://hub.docker.com/r/jose0612/so-backend (tag `1.0`)

## Archivos que agregamos al repositorio

```
backend/Dockerfile       imagen del backend (python:3.12-slim + gunicorn)
compose.yaml             servicios db y backend (Azure)
nginx/alejo.conf         configuración de Nginx de la EC2 (frontend)
nginx/api-alejo.conf     configuración de Nginx de la VM de Azure (proxy inverso)
frontend/config.js       API_URL con la URL pública de la API
```

## Parte 1 · EC2 + Nginx (sin Docker)

- EC2 Ubuntu con Security Group abierto en 22/80/443.
- `sudo apt install -y nginx git certbot python3-certbot-nginx`, clonar el repo y copiar `frontend/*` a `/var/www/alejo`.
- Sitio en `/etc/nginx/sites-available/alejo` (ver `nginx/alejo.conf`), enlazado en `sites-enabled`, sitio `default` eliminado.
- `sudo nginx -t` y `sudo systemctl reload nginx`.
- HTTPS: `sudo certbot --nginx -d alejo.scaleautomatization.tech`.

## Parte 2 · Azure + Docker

- VM Ubuntu 24.04, tamaño B2ats_v2, en North Central US (la región que permitió la suscripción de estudiantes), IP pública estática y NSG con 22/80/443.
- Docker con `curl -fsSL https://get.docker.com | sudo sh` y `sudo usermod -aG docker $USER`.
- Imagen construida con `backend/Dockerfile` en la propia VM y publicada en Docker Hub:
  ```bash
  docker build -t jose0612/so-backend:1.0 backend/
  docker push jose0612/so-backend:1.0
  ```
- En la VM: `.env` en la raíz (a partir de `backend/.env.example`; el real no se sube a GitHub), `db/init.sql` y `compose.yaml`; luego `docker compose up -d`. El host de la base de datos es `db` (nombre del servicio en Compose) y la base no publica puertos; el backend solo se publica en `127.0.0.1:8000`.
- Proxy inverso: Nginx + certbot en la VM (`nginx/api-alejo.conf`) hacia `127.0.0.1:8000`:
  ```bash
  sudo certbot --nginx -d api-alejo.scaleautomatization.tech
  ```

## Integración

- `frontend/config.js`: `API_URL = "https://api-alejo.scaleautomatization.tech"`.
- `.env` en Azure: `ORIGEN_PERMITIDO=https://alejo.scaleautomatization.tech` (exacto, sin `/` al final).
- Si se cambia el `.env`, recrear el backend: `docker compose up -d --force-recreate backend`.
- `init.sql` solo se ejecuta cuando el volumen de la base de datos está vacío; para reiniciarlo: `docker compose down -v`.
