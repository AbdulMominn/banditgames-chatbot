# Bandit Games Chatbot

A FastAPI chatbot for answering questions about games using Ollama and a PostgreSQL-backed game catalog.

## Overview

The API provides chat, game-list and game-rule routes alongside a health check. The application connects to an Ollama model for response generation.

## Technology stack

- Python and FastAPI
- Ollama
- PostgreSQL
- Docker Compose

## Local setup

Review `.env.example` and configure local service settings without committing credentials. Ensure the configured Ollama model is available.

```bash
docker compose up --build
```

## Project structure

- `app/` — API and application code
- `scripts/` — Game data utilities
- `Dockerfile` and `docker-compose.yml` — Container setup

See [the technical README](technical-readme/Readme.md) for endpoint examples and troubleshooting.
