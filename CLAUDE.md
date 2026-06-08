# CLAUDE.md — CustomerSupportAssistant

Project-level guidance for Claude Code. Inherits the global engineering standards in
`C:\Users\garyr\Documents\Workflows\memory\engineering-standards.md` (the IEOS). This file covers only
what is **specific and real** about this repository.

> IEOS pipeline: model before changing, smallest safe change, state risks. After finishing, route
> learnings to `Documents\Workflows\memory\` via `Documents\Workflows\08-learning\institutional-memory.md`.

---

## Project Overview

Customer Support Assistant — an ASP.NET Core (.NET 9) Web API that processes customer inquiries with
**Azure OpenAI** and manages users, projects, and task items. It is the back end for a Vite front end
(`customer-support-assistant-ui`, dev origin `http://localhost:5173`). Owner:
`github.com/grobinson4/CustomerSupportAssistant`, default branch `main`.

This is the most mature .NET repo in the portfolio: proper layering, real authentication, and real tests.
Use it as the **reference** for .NET auth and test conventions.

## Tech Stack (verified from `.csproj` and `Program.cs`)

- **Runtime:** .NET 9.0 Web API, minimal hosting. `Nullable` + `ImplicitUsings` enabled.
- **Data:** **EF Core 9 + SQL Server** (`AppDbContext`, migrations in `CustomerSupportAssistant.Persistence`).
  DB is **seeded on startup** via `DbInitializer.SeedAsync`. → The EF Core gotchas in
  `Documents\Workflows\memory\dev-gotchas.md` **apply here** (unlike keacast-api).
- **Auth:** **Azure AD / Microsoft Identity Web** + JWT Bearer (`AddMicrosoftIdentityWebApi`, config section
  `AzureAd`). Authentication **and** authorization are wired. Swagger uses OAuth2 auth-code + PKCE.
- **AI:** `Azure.AI.OpenAI` (`OpenAIClient`, config `AzureOpenAI:Endpoint` / `AzureOpenAI:Key`; throws on missing).
- **Telemetry:** Application Insights.
- **Hashing:** `BCrypt.Net-Next`.
- **Tests:** **xUnit** (`CustomerSupportAssistant.Tests.Unit`) — real tests exist (`UserTests.cs`, `UnitTest1.cs`).

> ⚠️ **Several packages are pre-release** (some `10.0.0-preview.*` and `Azure.AI.OpenAI 1.0.0-beta.5`).
> Treat upgrades and behavior changes with caution, and confirm before bumping. There is also minor **EF Core
> version drift** (API references 9.0.5, Persistence references 9.0.4) — align when you touch either.

## Layered structure (clean architecture)

```
CustomerSupportAssistant.API\            # Web host: Program.cs, Controllers, Models, appsettings
CustomerSupportAssistant.Business\       # Application services (InquiryProcessorService)
CustomerSupportAssistant.Domain\         # Domain entities (User, Project, TaskItem)
CustomerSupportAssistant.Infrastructure\ # Cross-cutting services (OpenAIService)
CustomerSupportAssistant.Persistence\    # AppDbContext, repositories, migrations, DbInitializer seed
CustomerSupportAssistant.Tests.Unit\     # xUnit tests
```

DI (from `Program.cs`): repositories `IUserRepository` / `IProjectRepository` / `ITaskItemRepository`
(Scoped), `InquiryProcessorService` (Scoped), `OpenAIService` + `OpenAIClient` (Singleton). Dependencies
point inward; keep them that way.

## Common Commands (run from repo root)

```powershell
dotnet restore CustomerSupportAssistant.sln
dotnet build CustomerSupportAssistant.sln
dotnet run --project CustomerSupportAssistant.API
dotnet test                                  # xUnit — REAL tests, use them as regression checks

# EF Core migrations (Persistence holds the migrations assembly):
dotnet ef migrations add <Name> --project CustomerSupportAssistant.Persistence --startup-project CustomerSupportAssistant.API
dotnet ef database update              --project CustomerSupportAssistant.Persistence --startup-project CustomerSupportAssistant.API
```

> Unlike the other repos, this one has a working test suite — **run `dotnet test` after behavior changes** and
> add tests for new behavior (xUnit conventions already established in `UserTests.cs`).

## Configuration

Config sections: `ConnectionStrings:DefaultConnection` (SQL Server), `AzureAd:*` (Instance, TenantId,
ClientId, Audience), `AzureOpenAI:Endpoint` / `AzureOpenAI:Key`, `ApplicationInsights:ConnectionString`.
Secrets belong in user-secrets / environment / KeePass — never in committed `appsettings*.json`.

## High-Risk Areas (preserve carefully; flag before changing)

1. **EF Core query behavior.** Watch N+1, lazy loading, and change tracking. Use explicit `Include` and
   `AsNoTracking()` on read paths. Review query translation before changing LINQ. (See `dev-gotchas.md`.)
2. **Database migrations + startup seeding.** Schema changes are migrations (an "Ask Before Doing" gate).
   `DbInitializer.SeedAsync` runs on **every startup** — ensure new seed logic is idempotent or it will
   duplicate/clobber data.
3. **Azure AD authentication.** Auth is correctly wired; do not weaken it. Changes to `AzureAd` config, token
   validation, or scopes (`access_as_user`) are auth changes — gate them.
4. **Secrets in config.** Azure OpenAI key, SQL connection string, App Insights connection string. Never commit
   real values.
5. **Pre-release dependencies.** See the warning above — don't upgrade preview packages casually.
6. **CORS.** Policy `AllowViteDev` allows `http://localhost:5173` with credentials. Tighten/extend deliberately
   for non-dev origins.

## Ask Before Doing (in addition to global rules)

- Adding or applying EF Core migrations / any schema change.
- Changing `DbInitializer` seed behavior.
- Modifying Azure AD auth, token validation, or scopes.
- Upgrading pre-release packages or the target framework.

## Validation expectations

Build must pass; **`dotnet test` must pass**; for data changes verify migrations apply cleanly and seeding stays
idempotent; exercise affected endpoints via Swagger (OAuth2/PKCE in Development). Record outcomes and surprises in IEOS memory.
