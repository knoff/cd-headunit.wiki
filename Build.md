# Сборка

## ESP32 (PlatformIO / Arduino)
```bash
pio run
pio run -t upload
pio device monitor
```

## SaaS
- Frontend (Vite) → билд в `backend/app/static/web/`
```bash
cd cd-saas/frontend
npm ci
npm run build
```
- Backend (FastAPI)
```bash
cd cd-saas/backend
python -m venv .venv && . .venv/Scripts/activate
pip install -e . "uvicorn[standard]"
uvicorn app.main:app --reload --port 8080
```

## Headunit
- docker-compose (по мере готовности) — см. `cd-headunit/compose/`.
