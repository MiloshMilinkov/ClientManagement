# Client Management

An employee directory with two ways to explore the data model. The Angular page displays sample employees, while the ASP.NET Core API reads employee records from SQLite.

> **⚠️ View only — not open source.**
> This code is public for viewing only. Copying, modifying, deploying, redistributing or reusing any part of it (code, design, texts or branding), or using it to train AI models, is not allowed without written permission. See [LICENSE](LICENSE).

## What’s connected

| Entry point | What it shows |
| --- | --- |
| [Angular employee list](Client/src/app/Components/Employees/employees-list) | A table of names, contact details, salaries and departments at `/` and `/employees`. |
| [`GET /Employees`](API/Controllers/EmployeesController.cs) | Employees returned by the repository. |
| `GET /Employees/{id}` | One employee, or **404** for an unknown ID. |

The [list component](Client/src/app/Components/Employees/employees-list/employees-list.component.ts) still supplies its own rows. Changing the database won’t change the table. Departments and roles have [domain models](Core/Entities), with no active management endpoints yet.

## Local development

Run the API and client in separate terminals, starting at the repository root.

| Project | Working directory | Commands |
| --- | --- | --- |
| ASP.NET Core 7 | [API](API) | `dotnet run` |
| Angular 22 | [Client](Client) | `npm ci` then `npm start` |

The client is available at [localhost:4200](http://localhost:4200). The API exposes Swagger UI in Development.

## How it was built

[Core](Core) defines the entities and repository interfaces. [Infrastructure](Infrastructure) implements employee queries and contains the EF Core context, migrations and seed data. The [Angular routes](Client/src/app/app-routing.module.ts) both load the employee list.

[Development workflow](https://github.com/MiloshMilinkov/claude-workflow)

## License

Copyright © 2024-2026 Miloš Milinkov. All rights reserved.

This project is proprietary and **not** open source. No licence is granted to use, copy, modify, deploy or distribute it. See [LICENSE](LICENSE) for the full terms. For permission requests, contact milos300399@gmail.com.

Security issues: see [SECURITY.md](SECURITY.md).
