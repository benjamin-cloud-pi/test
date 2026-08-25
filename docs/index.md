# test-apii

prueba test

## Endpoints

| Ruta | Descripción |
|------|-------------|
| `GET /` | Info del servicio |
| `GET /health` | Health check |
| `GET /api/v1/health` | Health check API |

## Stack

- **Runtime:** Python 3.12 + Flask
- **Container:** Docker (gunicorn en puerto 5000)
- **Deploy:** Helm + Argo CD
- **Namespace:** `platform`

## Desarrollo local

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python src/app.py
```

## Docker

```bash
docker build -t test-apii .
docker run -p 5000:5000 test-apii
```
