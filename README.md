# Filebright

Full-stack Retrieval-Augmented Generation (RAG) document chat application built with Laravel 12, MongoDB vector storage, OpenRouter embeddings, and Vue 3.

> **Status:** Archived. This repository is kept read-only as a reference snapshot.

## Stack

- **Backend (`backend/`):** PHP 8.2+, Laravel 12, Laravel Sanctum, PostgreSQL, MongoDB (`mongodb/laravel-mongodb`), `smalot/pdfparser`, OpenRouter API (embeddings & chat completions).
- **Frontend (`frontend/`):** Vue 3, Vite 7, PrimeVue 4, Vue Router.
- **Infrastructure:** Docker Compose (`docker-compose.yml`) with Nginx, PHP-FPM app, Laravel queue worker, PostgreSQL, and frontend services.

## Core Pipeline

1. Authenticated users upload documents (`POST /api/upload`).
2. A background queue job parses document text, splits it into chunks, generates embeddings via OpenRouter, and stores vectors in MongoDB.
3. Users query their uploaded documents (`POST /api/chat`), retrieving relevant chunks for grounded LLM answers.

## Local Setup

```bash
cp backend/.env.example backend/.env
# Configure DB_*, MONGODB_URI, and OPENROUTER_API_KEY in backend/.env
docker compose up --build
```

## License

GNU General Public License v3.0. See [LICENSE](LICENSE).
