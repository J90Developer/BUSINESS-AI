# BUSINESS AI

SaaS empresarial con inteligencia artificial para autónomos, pequeñas empresas, emprendedores, comercios, profesionales independientes y empresas de servicios.

## Estructura del Proyecto

```text
business-ai/
├── frontend/          # React + TypeScript + Vite + Tailwind CSS
├── backend/           # Python + FastAPI + SQLAlchemy + Alembic
├── database/          # Migraciones Alembic y seeds
├── docker/            # Dockerfiles de frontend y backend
├── docs/              # Documentación técnica y funcional
├── scripts/           # Scripts de backup y mantenimiento
├── docker-compose.yml # Orquestación PostgreSQL + Backend + Frontend
└── .env.example       # Plantilla de variables de entorno
```

## Arranque rápido en local (FASE 1)

### 1. Backend (FastAPI + Alembic)
```bash
cd backend
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload --port 8000
```
API docs en `http://localhost:8000/docs` y estado en `http://localhost:8000/api/v1/health`.

### 2. Frontend (React + Vite + Tailwind CSS)
```bash
cd frontend
npm install
npm run dev
```
Aplicación disponible en `http://localhost:5173`.

### 3. Con Docker Compose (PostgreSQL + Backend + Frontend)
```bash
cp .env.example .env
docker compose up --build
```
