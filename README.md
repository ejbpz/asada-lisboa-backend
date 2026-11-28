
# ASADA de Urbanización Lisboa - Backend

REST API developed with **ASP.NET Core 8** for the management of institutional information and digital content for ASADA de Urbanización Lisboa.

The application provides administrative and public endpoints, user authentication and role-based authorization, and content management capabilities. It uses PostgreSQL as its database and supports containerized deployment through Docker.

## Architecture

The solution follows a **N-Layer Architecture**, separating responsibilities into dedicated projects:

| Project | Description |
|---|---|
| `AsadaLisboaBackend` | Main ASP.NET Core application and API entry point. |
| `AsadaLisboaBackend.Models` | Data models, database context, and Entity Framework Core migrations. |
| `AsadaLisboaBackend.Repositories` | Repository implementations for data access. |
| `AsadaLisboaBackend.RepositoryContracts` | Repository interfaces and contracts. |
| `AsadaLisboaBackend.Services` | Application services and business logic. |
| `AsadaLisboaBackend.ServiceContracts` | Service interfaces and contracts. |
| `AsadaLisboaBackend.Utils` | Shared utilities and helper components. |
| `AsadaLisboaBackend.Tests` | Project designated for automated testing. |

Dependencies between layers are managed through **Dependency Injection**.

## Features

- **Authentication and Authorization:** User and role management using ASP.NET Core Identity and JWT authentication.
- **Role-Based Permissions:** Different authorization levels for administrative operations.
- **News Management:** Create, update, delete, and retrieve institutional news.
- **Document Management:** Administrative management and public access to institutional documents.
- **Image Management:** Upload and management of images used by the website.
- **Institutional Information:** Management of institutional details and information.
- **Member Management:** Administration and retrieval of institutional members.
- **Contact Management:** Contact information and contact form submissions.
- **Database Seeding:** Initial data population through a dedicated application seeder.
- **API Versioning:** Versioning support for the REST API.
- **API Documentation:** Swagger/OpenAPI documentation with JWT Bearer authentication support.

## Technologies

- **Framework:** ASP.NET Core 8
- **Language:** C#
- **ORM:** Entity Framework Core
- **Database:** PostgreSQL
- **Database Provider:** Npgsql
- **Authentication:** ASP.NET Core Identity, JWT
- **API Documentation:** Swagger / OpenAPI
- **Logging:** Serilog
- **Email:** Resend
- **Containerization:** Docker

## Getting Started

### Prerequisites

- .NET 8 SDK
- PostgreSQL
- Resend Token
- Entity Framework Core CLI

Install the EF Core CLI if it is not already available:

```bash
dotnet tool install --global dotnet-ef
```

### Clone the Repository

```bash
git clone https://github.com/ejbpz/asada-lisboa-backend.git
cd asada-lisboa-backend
```

### Restore Dependencies

```bash
dotnet restore
```

### Database Configuration

The application uses PostgreSQL and Entity Framework Core Code First migrations.

Configure the database connection string through the `ConnectionStrings__AsadaLisboaDB` environment variable or the corresponding application configuration.

Example PostgreSQL connection string:

```text
Host=localhost;Port=5432;Database=AsadaLisboaDB;Username=postgres;Password=your_password;
```

The database must be accessible to the application before applying migrations.

### Apply Database Migrations

Migrations are located in the `AsadaLisboaBackend.Models` project, while the main application project provides the database connection and startup configuration.

Run the following command from the solution root:

```bash
dotnet ef database update \
  --project AsadaLisboaBackend.Models \
  --startup-project AsadaLisboaBackend
```

To create a new migration:

```bash
dotnet ef migrations add MigrationName \
  --project AsadaLisboaBackend.Models \
  --startup-project AsadaLisboaBackend
```

### Run the Application

```bash
dotnet run --project AsadaLisboaBackend
```

By default, the application uses the configuration provided by ASP.NET Core. Make sure the required environment variables and database connection are configured before starting the application.

## Docker

A pre-built Docker image is available on Docker Hub:

[**ejbpz/asada-lisboa-backend**](https://hub.docker.com/r/ejbpz/asada-lisboa-backend)

You can pull the image using:

```bash
docker pull ejbpz/asada-lisboa-backend:ana
```

The repository includes a multi-stage Dockerfile to build and publish the application.

The build stage uses the .NET 8 SDK Alpine image, while the final stage uses the ASP.NET Core 8 Alpine runtime image. The application is published for the `linux-musl-x64` runtime.

### Build the Image

Run the following command from the repository root:

```bash
docker build -t asada-lisboa-backend .
```

### Run the Container

The application listens on port `8023`, as configured through `ASPNETCORE_URLS`.

```bash
docker run -d \
  --name asada-lisboa-backend \
  --env-file .env \
  -p 8023:8023 \
  -v "$(pwd)/wwwroot:/src/wwwroot" \
  asada-lisboa-backend
```

The volume mount makes the website's static content available inside the container and allows uploaded files and content used by the database seeder to persist outside the container.

The `.env` file must contain the required environment variables. The database connection must also point to a PostgreSQL instance reachable from the container.

## Environment Configuration

The application supports configuration through environment variables using the standard ASP.NET Core configuration naming convention. Double underscores (`__`) represent nested configuration sections.

The following variables are used to configure the application:

| Variable | Description |
|---|---|
| `ASPNETCORE_URLS` | Application listening address and port. |
| `ConnectionStrings__AsadaLisboaDB` | PostgreSQL connection string. |
| `JwtOptions__KEY` | JWT signing key. |
| `DefaultUserOptions__RUN` | Enables or disables default user creation. |
| `DefaultUserOptions__EMAIL` | Default user email address. |
| `DefaultUserOptions__PASSWORD` | Default user password. |
| `RESEND_API_TOKEN` | Resend API token for email services. |
| `ContactEmailOptions__CONTACT_EMAIL` | Institutional contact email address. |
| `ReceiptOptions__DOMAIN_RECEIPTS` | Receipt domain configuration. |
| `ReCaptchaOptions__SECRET_KEY` | Google reCAPTCHA secret key. |

**Important:** Never commit actual credentials, API tokens, signing keys, or other sensitive configuration values to the repository. Use environment variables or an appropriate secrets management mechanism.

## API Documentation

Swagger is enabled only in the **Development** environment.

When running the application in Development, the interactive API documentation is available through the Swagger UI endpoint:

```text
/swagger
```

The documentation includes API versioning support and JWT Bearer authentication configuration, allowing authenticated endpoints to be tested directly from the interface.

## Logging

The application uses **Serilog** for structured logging, with file-based logging configured through the application settings.

Log files are configured with daily rolling intervals and file size limits.


## Author

Developed and maintained by **ejbpz**.

## License

Copyright (C) 2026 ejbpz.

This project is licensed under the **GNU General Public License v3.0 only**.

You are free to use, study, modify, and distribute this software under the terms and conditions of the license.

See the [LICENSE](LICENSE) file for the complete license text.
