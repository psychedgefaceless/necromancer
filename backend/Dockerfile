# Necromancer backend — FastAPI (Python 3.12)
# Build from the REPO ROOT (so `backend.app.*` imports resolve):
#   docker build -f backend/Dockerfile -t necromancer-backend .
# Run:
#   docker run --rm -p 8000:8000 -e CORS_ORIGINS=http://localhost:5173 necromancer-backend
# Notes:
# - git is required: the workspace manager uses `git apply --check` / `git apply`
#   and `git clean -fd` for patching and rollback.
# - This image does NOT include a Docker daemon. Guardian's container sandbox
#   therefore reports "sandbox unavailable" and returns needs_review (runtime
#   tests disabled, never run on the host) unless the deployment provides a
#   separate sandbox worker / Docker socket — which is deliberately NOT
#   mounted here. See DEPLOYMENT_GUIDE.md §2 and DEMO_READINESS.md.
FROM python:3.12-slim

WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends git \
    && rm -rf /var/lib/apt/lists/*

COPY backend/requirements.txt ./requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

COPY backend/app ./backend/app
COPY backend/__init__.py ./backend/__init__.py
COPY pytest.ini ./pytest.ini

ENV PYTHONUNBUFFERED=1
ENV HOST=0.0.0.0
# Render / Fly / Railway set $PORT; default to 8000 locally.
EXPOSE 8000

CMD ["sh", "-c", "uvicorn backend.app.main:app --host 0.0.0.0 --port ${PORT:-8000}"]
