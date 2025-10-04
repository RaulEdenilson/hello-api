# Hello API (Paso 1: API + Repo)

API mínima con FastAPI que responde `{"message": "hola mundo"}` en `/`.
Este repo está listo para ser el **app-repo** del flujo GitOps.

## Requisitos
- Python 3.11+ (recomendado 3.12)
- Git
- (Opcional) Docker
- (Opcional) GitHub CLI (`gh`)

## Ejecutar local (sin Docker)
```bash
python -m venv .venv
# Linux/Mac
source .venv/bin/activate
# Windows (PowerShell)
# .venv\Scripts\Activate.ps1

pip install -r requirements.txt
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000

# Probar
curl http://localhost:8000/
# → {"message":"hola mundo"}
```

## Ejecutar con Docker
```bash
docker build -t hello-api:local .
docker run --rm -p 8000:8000 hello-api:local
# http://localhost:8000/
```

## Inicializar git y subir a GitHub

### Opción A: con GitHub CLI (rápido)
```bash
git init
git add .
git commit -m "chore: bootstrap hello-api"
gh repo create hello-api --private --source=. --remote=origin --push
```

### Opción B: manual
```bash
git init
git add .
git commit -m "chore: bootstrap hello-api"
git branch -M main
# Crea un repo vacío en GitHub llamado hello-api y copia la URL
git remote add origin https://github.com/<tu-usuario>/hello-api.git
git push -u origin main
```
