# Weather WeatherUI Solution

Full-stack weather monitoring and forecasting solution built with ASP.NET Core 8.0.

The solution consists of two applications:

- **WeatherCoreApi** – RESTful backend API for authentication, weather data ingestion, forecasts, observations, and admin/analytics endpoints.
- **WeatherUI** – ASP.NET Core MVC web application that consumes the Core API and provides dashboards, charts, and admin tools.

---

## Solution Structure

- **WeatherCoreApi/**
	- ASP.NET Core Web API (net8.0)
	- MySQL database access via EF Core + Pomelo
	- JWT-based authentication and authorization
	- Swagger/OpenAPI documentation
	- Integration with an external ML forecast service (e.g., Django API)

- **WeatherUI/**
	- ASP.NET Core MVC app (net8.0)
	- Cookie-based authentication for the web UI
	- Typed `HttpClient` clients to call WeatherCoreApi
	- Admin dashboard for users, API logs, DB views, and functions
	- Weather dashboard with forecasts and observations

Solution file:

- `WeatherUI.sln` – opens both projects together.

---

## High-Level Architecture

```text
Browser (User)
	 ↓
WeatherUI (ASP.NET Core MVC, cookie auth)
	 ↓  HTTP (typed HttpClient, Bearer token)
WeatherCoreApi (ASP.NET Core Web API, JWT auth)
	 ↓
MySQL (weather_system)

Optional:
WeatherCoreApi → ML Forecast Service (HTTP, e.g. Django) → writes back into MySQL
```

Key ideas:

- Web UI **never** talks directly to the database – it always goes through WeatherCoreApi.
- Web UI keeps user sessions with **cookies**, while the Core API protects its endpoints with **JWT bearer tokens**.
- Some endpoints ingest or generate data (e.g., ML forecasts) and persist them in MySQL.

---

## Features

**Backend (WeatherCoreApi)**

- User registration (`/api/auth/register`) with hashed passwords (BCrypt)
- User login (`/api/auth/login`) returning a signed JWT token
- Weather forecasts
	- `GET /api/weather/today-hourly` – today’s hourly forecast for the default location
	- `GET /api/weather/next-3days` – next 3 calendar days, grouped with min/max per day
	- `POST /api/weather/ml/pull` – pulls forecasts from the external ML service and inserts them into MySQL
- Observations and history (via specific controllers and DB views)
- Admin / monitoring endpoints
	- Users, roles, and active flags
	- API log table and API usage-by-day views
	- Jobs and job logs (for scheduled processes)
- Health checks & simple diagnostics endpoints

**Frontend (WeatherUI)**

- Public pages
	- Home dashboard with:
		- Next 3 days forecast (from Core API)
		- Last 3 days observations (from Core API)
	- About and Contact pages
- Authentication (AccountController)
	- Register: posts to Core API `/api/auth/register`
	- Login: posts to Core API `/api/auth/login`, then opens a **cookie** session in the UI
	- Logout: clears the auth cookie
- Role-based authorization
	- Uses the `role` claim from the JWT (sent via cookie claim) to control admin access
	- `[Authorize(Roles = "admin")]` protects admin endpoints
- Admin area (AdminController)
	- Users: list, activate/deactivate, delete
	- Database Views: show
		- Current weather summary
		- Last 7 days observation count
		- Daily API usage stats
	- Database Functions: interactively test MySQL functions such as:
		- Feels-like temperature
		- Wind direction text
	- Database Stats: show
		- Total users (masked view)
		- Recent API logs (masked view)
		- Daily API usage chart data
- ML forecast trigger
	- From the Home page (admin-only) the UI can call Core API `POST /api/weather/ml/pull` to ingest fresh ML forecasts.

---

## Technology Stack

- **Platform**: .NET 8 (ASP.NET Core)
- **Language**: C#
- **Web frameworks**:
	- ASP.NET Core Web API (WeatherCoreApi)
	- ASP.NET Core MVC + Razor Views (WeatherUI)
- **Database**: MySQL (via Pomelo.EntityFrameworkCore.MySql)
- **ORM**: Entity Framework Core
- **Authentication**:
	- JWT bearer (WeatherCoreApi, `Microsoft.AspNetCore.Authentication.JwtBearer`)
	- Cookie-based auth (WeatherUI, `Microsoft.AspNetCore.Authentication.Cookies`)
- **Security**: BCrypt for password hashing (`BCrypt.Net-Next`)
- **API Docs**: Swagger (Swashbuckle.AspNetCore)

---

## Prerequisites

- .NET SDK 8.0+
- MySQL server 8.x (or compatible)
- (Optional) External ML forecast service reachable over HTTP (see `MlForecast` config)
- Windows, macOS, or Linux
- Either:
	- Visual Studio 2022+ **or**
	- `dotnet` CLI + your preferred editor (e.g., VS Code)

---

## Configuration

### WeatherCoreApi configuration

File: `WeatherCoreApi/appsettings.json`

Relevant sections:

```json
"ConnectionStrings": {
	"DefaultConnection": "Server=...;Port=3306;Database=weather_system;User=weather_app;Password=...;"
},
"Jwt": {
	"Key": "your-secret-key",
	"Issuer": "WeatherCoreApi",
	"Audience": "WeatherClients",
	"ExpiresMinutes": 60
},
"DefaultLocationId": "4",
"MlForecast": {
	"BaseUrl": "http://127.0.0.1:8000",
	"Path": "/api/forecast/"
}
```

- **ConnectionStrings:DefaultConnection**
	- MySQL connection string used by `AppDbContext`.
	- Replace with your own server, database, user, and password.
- **Jwt**
	- `Key`: symmetric signing key for JWT tokens (keep this secret; use a stronger key in real deployments).
	- `Issuer` / `Audience`: must match what the Web UI expects when validating tokens.
	- `ExpiresMinutes`: token lifetime (also validated in `Program.cs`).
- **DefaultLocationId**
	- Used by Weather and ML controllers as the default `location_id` filter.
- **MlForecast**
	- `BaseUrl` + `Path` define where ML forecasts are pulled from (e.g., a Django API).

> Note: `Program.cs` validates that `ConnectionStrings:DefaultConnection` and all `Jwt` fields are present. If they are missing, the application will throw with a clear message on startup.

### WeatherUI configuration

File: `WeatherUI/appsettings.json`

```json
"CoreApi": {
	"BaseUrl": "https://localhost:7031"
}
```

- **CoreApi:BaseUrl**
	- Base URL of WeatherCoreApi used by all typed `HttpClient` instances in the UI.
	- Must match the URL where WeatherCoreApi actually runs (see `WeatherCoreApi/Properties/launchSettings.json`).

If you change ports or protocols, update this value accordingly.

---

## Database Model

`AppDbContext` (in `WeatherCoreApi/Data/AppDbContext.cs`) maps the main tables and read-only views:

Tables:

- `locations` – master data for locations
- `weather_forecasts` – forecast points (per location, per forecast time, with generated_at batches)
- `weather_observations` – observed weather data
- `users` – application users (with hashed passwords, roles, active flags)
- `roles` – available roles (e.g., `admin`, `user`)
- `api_log` – per-request API logging (endpoint, method, status code, response time, user, etc.)
- `jobs` / `job_log` – background jobs and their execution history

Views (read-only):

- `vw_next_3days_forecast_latest`
- `vw_users_masked`
- `vw_api_log_masked`
- `vw_current_weather`
- `vw_today_hourly_forecast`
- `vw_next_3days_forecast`
- `vw_observations_last_7days`
- `vw_api_usage_daily`

> Migrations or SQL schema scripts are **not** included in this repository. You must create the schema manually or from your existing environment, following the entity definitions.

---

## Running the Solution

### 1. Restore dependencies

From the solution root (where `WeatherUI.sln` is located):

```bash
dotnet restore
```

### 2. Ensure MySQL database is available

- Create a database (e.g., `weather_system`).
- Create a user (e.g., `weather_app`) and grant it permissions on that database.
- Update `WeatherCoreApi/appsettings.json` → `ConnectionStrings:DefaultConnection` accordingly.
- Create the necessary tables and views according to the models in `WeatherCoreApi.Models.Entities` and `WeatherCoreApi.Models.Views`.

### 3. Run WeatherCoreApi

Using the CLI:

```bash
dotnet run --project WeatherCoreApi
```

By default (see `WeatherCoreApi/Properties/launchSettings.json`):

- HTTP: `http://localhost:5254`
- HTTPS: `https://localhost:7031` (Swagger is at `/swagger`)

You should be able to open:

- `https://localhost:7031/swagger`

### 4. Run WeatherUI

Using the CLI:

```bash
dotnet run --project WeatherUI
```

By default (see `WeatherUI/Properties/launchSettings.json`):

- HTTP: `http://localhost:5124`
- HTTPS: `https://localhost:7258`

Make sure `WeatherUI/appsettings.json` → `CoreApi:BaseUrl` points to the running Core API URL (e.g., `https://localhost:7031`).

### 5. Running from Visual Studio

1. Open `WeatherUI.sln`.
2. Right-click the solution → **Set Startup Projects…**.
3. Choose **Multiple startup projects** and set both:
	 - `WeatherCoreApi` – Action: Start
	 - `WeatherUI` – Action: Start
4. Press F5.

Then open the Weather UI URL shown in the browser (typically `https://localhost:7258`).

---

## Authentication & Authorization Flow

1. User opens WeatherUI and navigates to `/Account/Login`.
2. Login form posts to Web UI `AccountController.Login`.
3. Web UI calls Core API `POST /api/auth/login` via `CoreApiAuthClient`.
4. Core API validates credentials, generates a JWT token, and returns it along with user info and role.
5. Web UI creates a cookie auth session containing:
	 - `NameIdentifier` (user id)
	 - `Name` (full name or email)
	 - `Email`
	 - `Role` claim (e.g., `admin`, `user`)
	 - `access_token` claim (the JWT token string)
6. For subsequent Core API calls, `AuthTokenHandler` reads the `access_token` claim and adds an `Authorization: Bearer <token>` header automatically.
7. Core API protects sensitive endpoints with `[Authorize]` or `[Authorize(Roles = "admin")]` using the JWT bearer handler configured in its `Program.cs`.

---

## Notable Endpoints (Non-Exhaustive)

**Auth (WeatherCoreApi)**

- `POST /api/auth/register` – create a new user with `user` role
- `POST /api/auth/login` – authenticate and receive a JWT token

**Weather (WeatherCoreApi)**

- `GET /api/weather/today-hourly` – today’s hourly forecast for `DefaultLocationId`
- `GET /api/weather/next-3days` – latest forecast batches for the next 3 days, grouped per day
- `POST /api/weather/ml/pull` – trigger ML forecast ingestion for the default location

**Other controllers (WeatherCoreApi)**

- `ObservationController` – observation data APIs
- `ForecastHistoryController` – historical forecast data
- `AdminUsersController` – admin operations on users
- `ApiLogController` – API log access
- `ViewsController` – read-only endpoints powered by DB views (current weather, API usage, etc.)
- `FunctionsController` – wrappers around DB functions (feels-like temperature, wind direction, etc.)
- `HealthController`, `IngestController` – health checks and ingestion utilities

**WeatherUI Controllers**

- `HomeController`
	- `Index` – main dashboard (forecasts + observations)
	- `PullMlForecast` – admin-only action that calls `POST /api/weather/ml/pull`
- `AccountController`
	- `Login`, `Register`, `Logout` – authentication flows
- `AdminController` (admin-only)
	- `Index` – user management (activate/deactivate/delete)
	- `DatabaseViews` – preview current weather, observation counts, API usage
	- `DatabaseFunctions` – test functions (feels-like, wind direction)
	- `DatabaseStats` – statistics from masked views and API logs
- `ForeCastHistoryController` – UI around forecast history data

---

## Security Notes

- **Do not reuse** the sample connection string credentials or JWT key in any real environment.
- Store secrets (DB passwords, JWT key) in a secure secret manager or environment variables in production.
- API logging includes endpoints, status codes, and timings; consider log retention and privacy for real deployments.

---

## Troubleshooting

- **Core API fails to start**
	- Check `ConnectionStrings:DefaultConnection` (MySQL reachable, DB exists).
	- Check `Jwt` section is fully configured; otherwise `Program.cs` throws an `InvalidOperationException`.

- **WeatherUI cannot reach Core API**
	- Verify `WeatherUI/appsettings.json` → `CoreApi:BaseUrl` matches the actual Core API URL and protocol (HTTP vs HTTPS).
	- Make sure Core API is running before you start WeatherUI.

- **401 / 403 errors on admin pages**
	- Ensure your user has the `admin` role in the database.
	- Confirm your JWT issuer/audience and signing key in Core API match what WeatherUI uses.

- **ML forecast ingestion fails**
	- Check that the ML service is reachable at `MlForecast:BaseUrl + Path`.
	- Look at Core API logs and the `jobs` / `job_log` tables for more details.

---

## License

See `LICENSE.txt` for licensing information.
