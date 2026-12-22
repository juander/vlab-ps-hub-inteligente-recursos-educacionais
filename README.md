# vlab-ps-hub-inteligente-recursos-educacionais

Aplicação web para cadastrar recursos educacionais, com um assistente que sugere descrição e tags usando o Google Gemini. Feita como desafio de um processo seletivo.

[English](README.en.md)

## Problema

Manter um catálogo de materiais com busca por filtros e reduzir o trabalho de descrever cada um, sem que a falha da IA impeça o cadastro.

## Como rodar

Docker e uma chave da API do Gemini.

```bash
cp backend/.env.example backend/.env
```

Defina `GEMINI_API_KEY` em `backend/.env` (`GEMINI_MODEL` é opcional) e suba:

```bash
docker compose up -d --build
```

Interface em `http://localhost:5173`, API em `http://localhost:8000`. Para mudar a URL da API no frontend, exporte `VITE_API_URL` antes do build.

API: `GET`, `POST`, `PUT` e `DELETE` em `/api/v1/resources`, `POST /api/v1/resources/smart-assist` e `GET /health`.

Testes (fora do contêiner, que não instala as dependências de desenvolvimento):

```bash
cd backend
composer install
cp .env.example .env
php artisan key:generate
php artisan test
```

## Decisões técnicas

- Chamada ao Gemini com limite de 10 segundos e uma nova tentativa.
- Após três falhas, o assistente fica suspenso por 60 segundos.
- A resposta da IA é validada antes de chegar à interface, que mostra o erro quando a geração falha.
- Cada chamada é registrada em log estruturado e no banco, com tokens e latência.
- GitHub Actions roda Pint, PHPUnit e o build do frontend.

## Limites conhecidos

A API não tem autenticação e a configuração é para ambiente local.

## Stack

PHP 8.3, Laravel 11, PostgreSQL 16, PHPUnit, React, TypeScript, Vite, React Query, Tailwind CSS, Docker Compose.

## Autoria

Juan Henrique Aguiar Paes (2026).
