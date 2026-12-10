<p align="right"><a href="https://github.com/enesthedev/dotnet6-ef-minimal-api-example/blob/master/README_TR.md" title="Bu sayfayı Türkçe olarak görüntüle" target="_blank"><img height="20" src="https://raw.githubusercontent.com/enesthedev/art/master/see-at-turkish.ico"/></a></p>

<p align="center">
  <img src=".github/assets/logo.svg" alt="Pizza Store EF logo" width="160">
</p>

<h1 align="center">Pizza Store EF API</h1>

<p align="center">
  A .NET 6 minimal API that stores pizzas in SQLite with Entity Framework Core.
</p>

<p align="center">
  <a href="#requirements">Requirements</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#endpoints">Endpoints</a> ·
  <a href="#project-structure">Project structure</a>
</p>

This project is the result of the Microsoft Learn .NET 6 learning path modules. It is a small CRUD API for pizzas, built with ASP.NET Core minimal APIs, documented with Swagger, and backed by a SQLite database through Entity Framework Core. Unlike the in-memory version, your changes survive a restart.

## Features

- **Minimal API.** All routes are mapped in `Program.cs` with `MapGet`, `MapPost`, `MapPut` and `MapDelete`. No controllers.
- **CRUD for pizzas.** List, read, create, update and delete a pizza with an `Id`, a `Name` and a `Description`.
- **SQLite with EF Core.** `PizzaDb` is a `DbContext` registered with `AddSqlite`. The `InitialCreate` migration creates the `Pizzas` table.
- **Swagger UI.** The OpenAPI document "PizzaStore EF API v1" is generated with Swashbuckle.

## Requirements

| Tool | Version |
|---|---|
| .NET SDK | 6.0 (`net6.0`) |
| Entity Framework Core (Sqlite, Design) | 6.0, restored by `dotnet restore` |
| Swashbuckle.AspNetCore | 6.2.3, restored by `dotnet restore` |
| `dotnet-ef` tool | To apply the migration |
| SQLite | SQLite libraries on your OS |
| Editor | Any IDE for C# development |

## Getting started

```bash
git clone https://github.com/enesthedev/dotnet6-ef-minimal-api-example.git
cd dotnet6-ef-minimal-api-example
dotnet tool install --global dotnet-ef
dotnet ef database update
dotnet run
```

`dotnet ef database update` applies the `InitialCreate` migration and creates `Pizzas.db` in the project folder. The app does not run migrations on startup, so do this once before the first request.

The database file comes from the `Pizzas` connection string. When it is not set, the app falls back to `Data Source=Pizzas.db`. `*.db` files are ignored by git.

The `PizzaStoreEF` launch profile starts the API at:

- `https://localhost:7182`
- `http://localhost:5229`

Open `https://localhost:7182/swagger` for the Swagger UI. The OpenAPI document is at `/swagger/v1/swagger.json`.

## Endpoints

| Method | Route | Body | Returns |
|---|---|---|---|
| `GET` | `/` | | `Hello World!` |
| `GET` | `/pizzas` | | All pizzas |
| `GET` | `/pizza/{id}` | | The pizza with that `id`, or `null` |
| `POST` | `/pizzas` | Pizza JSON | `201 Created` with the new pizza |
| `PUT` | `/pizza/{id}` | Pizza JSON | `204 No Content`, or `404` if not found |
| `DELETE` | `/pizza/{id}` | | `200 OK`, or `404` if not found |

A pizza looks like this:

```json
{ "id": 1, "name": "Margherita", "description": "Tomato, mozzarella and basil" }
```

## Project structure

| Path | Contents |
|---|---|
| `Program.cs` | Service setup, Swagger and all routes |
| `Pizza.cs` | The `Pizza` model and the `PizzaDb` context |
| `Migrations/` | The `InitialCreate` migration and model snapshot |
| `Properties/launchSettings.json` | Launch profiles and ports |
