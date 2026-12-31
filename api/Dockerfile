FROM python:3.12-slim-bookworm

LABEL org.opencontainers.image.title="roombook-api" \
      org.opencontainers.image.authors="Yasmine Adnan" \
      org.opencontainers.image.version="1.0"

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

RUN useradd --create-home --uid 1000 appuser

WORKDIR /app

# Les dépendances avant le code : cette couche reste en cache tant que requirements.txt ne change pas
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

# UID d'appuser (utilisateur non root)
USER 1000

EXPOSE 5000

CMD ["gunicorn", "--bind", "0.0.0.0:5000", "app:app"]
