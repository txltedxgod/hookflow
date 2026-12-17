# hookflow

[English](README.md) · [Українська](README.uk.md)

[![CI](https://github.com/txltedxgod/hookflow/actions/workflows/ci.yml/badge.svg)](https://github.com/txltedxgod/hookflow/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/License-MIT-3DA639.svg)

Webhook subscription and delivery engine built with **C# / .NET 8**, **EF Core (SQLite)**, **BackgroundService**, and **HMAC-SHA256** payload signing (`X-HookFlow-Signature`).

## Highlights

- **Focused C# codebase** — structured around `Dockerfile`.
- **Automated verification** — includes local checks and GitHub Actions CI.

---

## Architecture

```mermaid
flowchart LR
    CLI[Client / HTTP] --> API[FastAPI / App Entrypoint]
    API --> SVC[Core Logic & Storage]
```

## Project layout

```text
Dockerfile
HookFlow.sln
docker-compose.yml
src/ (HookFlow)
tests/ (HookFlow.Tests)
```

## Quick start

```bash
dotnet restore HookFlow.sln
dotnet run --project src/HookFlow
```

### Docker Compose

```bash
docker compose up --build
```

## Testing

```bash
dotnet test HookFlow.sln --verbosity normal
```

## License

[MIT](LICENSE)
