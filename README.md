# remp-api

A backend REST API built with ASP.NET Core, designed with a clean layered architecture and a focus on maintainability and real-world backend practices.  
This project is actively being developed and refined with additional features, integrations, and improvements.

## Tech Stack
- ASP.NET Core (.NET)
- C#
- RESTful API design
- Entity Framework Core
- SQL-based persistence
- MongoDB (for selected data scenarios)
- Docker (for local infrastructure services)

## Architecture Overview
The project follows a layered structure to separate concerns and improve testability:

- **Controllers** – HTTP endpoints and request handling  
- **Domain** – Core business entities and rules  
- **DTOs** – Data transfer objects for API contracts  
- **Data** – Data access and persistence logic  
- **Constants / Collections** – Shared definitions and helpers  

This structure is designed to scale as the application grows.

## Features (Current)
- RESTful API endpoints for core domain operations
- Clean separation between API, domain, and data layers
- Configuration via environment-based settings
- Ready for local development with containerized dependencies

## Configuration & Environment
Sensitive configuration values are **not stored in source control**.

- `appsettings.json` contains safe default / placeholder values
- Local development secrets are loaded via:
  - `appsettings.Development.json` (ignored by Git)
  - or environment variables

This setup follows standard ASP.NET Core configuration best practices.

## Running Locally

### Prerequisites
- .NET SDK
- Docker (for database services)

### Run the API
```bash
dotnet restore
dotnet build
dotnet run
