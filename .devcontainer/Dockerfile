FROM mcr.microsoft.com/devcontainers/python:3.13

# uv (Paketmanager des Kurses)
COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

# Systembibliotheken: libmagic für python-magic, poppler für pdf2image
RUN apt-get update \
    && apt-get install -y --no-install-recommends libmagic1 poppler-utils \
    && rm -rf /var/lib/apt/lists/*
