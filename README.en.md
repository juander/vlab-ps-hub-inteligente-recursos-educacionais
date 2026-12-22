# vlab-ps-hub-inteligente-recursos-educacionais

Web application to register educational resources, with an assistant that suggests description and tags using Google Gemini. Built as a hiring process challenge.

[Português](README.md)

## Problem

Keep a catalogue of materials with filtering and reduce the work of describing each one, without an AI failure blocking registration.

## Running

Docker and a Gemini API key.

```bash
cp backend/.env.example backend/.env
```

Set `GEMINI_API_KEY` in `backend/.env` (`GEMINI_MODEL` is optional) and start:

```bash
docker compose up -d --build
```

Interface at `http://localhost:5173`, API at `http://localhost:8000`. To change the API URL used by the frontend, export `VITE_API_URL` before building.

API: `GET`, `POST`, `PUT` and `DELETE` on `/api/v1/resources`, `POST /api/v1/resources/smart-assist` and `GET /health`.

Tests (outside the container, which does not install development dependencies):

```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
php artisan test
```

## Technical decisions

- Gemini call with a 10-second timeout and one retry.
- After three failures the assistant is suspended for 60 seconds.
- The AI response is validated before reaching the interface, which shows the error when generation fails.
- Every call is recorded in a structured log and in the database, with tokens and latency.
- GitHub Actions runs Pint, PHPUnit and the frontend build.

## Known limitations

The API has no authentication and the setup targets a local environment.

## Stack

PHP 8.3, Laravel 11, PostgreSQL 16, PHPUnit, React, TypeScript, Vite, React Query, Tailwind CSS, Docker Compose.

## Authorship

Juan Henrique Aguiar Paes (2026).
