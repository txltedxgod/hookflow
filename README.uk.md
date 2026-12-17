# hookflow

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/hookflow/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/hookflow/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Сервіс підписок і доставки вебхуків на **C# / .NET 8**, **EF Core (SQLite)**, **BackgroundService** та підписом **HMAC-SHA256** (`X-HookFlow-Signature`).

## Ключові особливості

- **Чітка структура на C#** — основні компоненти зосереджені в `Dockerfile`.
- **Автоматична перевірка** — локальні тести та GitHub Actions CI.

---

## Архітектура

```mermaid
flowchart LR
    CLI[Клієнт / HTTP] --> API[FastAPI / Точка входу]
    API --> SVC[Основна логіка та сховище]
```

## Структура проєкту

```text
Dockerfile
HookFlow.sln
docker-compose.yml
src/ (HookFlow)
tests/ (HookFlow.Tests)
```

## Швидкий старт

```bash
dotnet restore HookFlow.sln
dotnet run --project src/HookFlow
```

### Docker Compose

```bash
docker compose up --build
```

## Тестування

```bash
dotnet test HookFlow.sln --verbosity normal
```

## Ліцензія

[MIT](LICENSE)
