# Copilot Instructions for Bloomie

## Project Overview
- **Bloomie** is an ASP.NET Core MVC application with a layered architecture.
- Major folders:
  - `Controllers/`: MVC controllers for user-facing web endpoints.
  - `ApiControllers/`: API endpoints for client/server communication.
  - `Areas/`: Feature-based submodules (Admin, Manager, Staff) for role-specific logic.
  - `Data/`: Entity Framework Core models and `ApplicationDbContext` for database access.
  - `Services/`, `Libraries/`, `Middleware/`: Business logic, integrations, and cross-cutting concerns.
  - `Views/`, `ViewComponents/`, `wwwroot/`: UI, partials, and static assets.

## Build & Run
- Use `dotnet build` to build and `dotnet run` to start the app from the project root.
- Solution file: `Bloomie.sln`. Main project: `Bloomie.csproj`.
- App settings: `appsettings.json` and `appsettings.Development.json`.

## Data & Migrations
- Database context: `Data/ApplicationDbContext.cs`.
- Migrations in `Migrations/` (use `dotnet ef migrations add <Name>` and `dotnet ef database update`).

## Patterns & Conventions
- Controllers are split between `Controllers/` (web) and `ApiControllers/` (API).
- Areas are used for role-based separation; each area has its own controllers and views.
- Services and libraries encapsulate business logic and integrations (e.g., `Libraries/VnpayLibrary.cs`).
- Middleware in `Middleware/` for cross-cutting concerns (e.g., logging).
- Use dependency injection for services via constructor injection.
- Entity Framework Core is used for data access; models are in `Data/`.

## Testing & Debugging
- No explicit test folder found; add tests in a `Tests/` directory if needed.
- Debug using standard .NET Core tools (`dotnet run`, breakpoints in VS Code/Visual Studio).

## Integration Points
- External payment integration: see `Libraries/VnpayLibrary.cs`.
- API endpoints: see `ApiControllers/` for RESTful interfaces.
- Middleware for logging: `Middleware/UserAccessLoggingMiddleware.cs`.

## Examples
- To add a new API endpoint: create a controller in `ApiControllers/` and register routes.
- To add a new area: create a folder in `Areas/`, add controllers/views, and update routing if needed.

## Tips for AI Agents
- Follow the existing folder structure and naming conventions.
- Reference `ApplicationDbContext` for data access patterns.
- Use dependency injection for new services.
- Check for role-based logic in `Areas/` before adding new features.

---
For questions or unclear patterns, ask for clarification or examples from the user.
