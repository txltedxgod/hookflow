# HookFlow

[English](README.md) · [Українська](README.uk.md)

Сервіс підписок і доставки вебхуків на **C# / .NET 8**, **EF Core (SQLite)**, **BackgroundService** та підписом **HMAC-SHA256** (`X-HookFlow-Signature`).

---

## Архітектура

- **API (`src/HookFlow/Program.cs`)**: Ендпоїнти для керування підписками (`/api/subscriptions`), публікації подій (`POST /api/events/publish`), перегляду доставок (`/api/deliveries`) та статистики (`/api/stats`).
- **Фоновий воркер**: Опитує чергу доставок і повторює невдалі спроби з експоненційною затримкою.
- **Підпис (`SignatureService`)**: Підписує вихідні запити вебхуків за допомогою HMAC-SHA256.
- **Сховище**: SQLite через Entity Framework Core (`./data` у Docker Compose).

## Швидкий старт

```bash
dotnet restore HookFlow.sln
dotnet run --project src/HookFlow
```

### Docker Compose

```bash
docker compose up --build
```

API працює на порту `5000`.

## Тестування

```bash
dotnet test HookFlow.sln --verbosity normal
```

Юніт-тести (`tests/HookFlow.Tests/SignatureServiceTests.cs`) перевіряють генерацію підписів `SignatureService`.

## Ліцензія

[MIT](LICENSE)
