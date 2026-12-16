# HookFlow

[English](README.md) · [Українська](README.uk.md)

Webhook subscription and delivery engine built with **C# / .NET 8**, **EF Core (SQLite)**, **BackgroundService**, and **HMAC-SHA256** payload signing (`X-HookFlow-Signature`).

---

## Architecture

- **API (`src/HookFlow/Program.cs`)**: Endpoints for managing subscriptions (`/api/subscriptions`), publishing events (`POST /api/events/publish`), inspecting deliveries (`/api/deliveries`), and stats (`/api/stats`).
- **Background Worker**: Polls pending deliveries and retries failed attempts with exponential backoff.
- **Signing (`SignatureService`)**: Signs outbound webhook payloads using HMAC-SHA256.
- **Storage**: SQLite via Entity Framework Core (`./data` in Docker Compose).

## Quick Start

```bash
dotnet restore HookFlow.sln
dotnet run --project src/HookFlow
```

### Docker Compose

```bash
docker compose up --build
```

The API listens on port `5000` with Swagger UI available in development mode.

## Testing

```bash
dotnet test HookFlow.sln --verbosity normal
```

Unit tests (`tests/HookFlow.Tests/SignatureServiceTests.cs`) cover `SignatureService` HMAC-SHA256 generation.

## License

[MIT](LICENSE)
