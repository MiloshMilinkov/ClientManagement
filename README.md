# Client Management

> **⚠️ View only — not open source.**
> This code is public for viewing only. Copying, modifying, deploying, redistributing or reusing any part of it (code, design, texts or branding), or using it to train AI models, is not allowed without written permission. See [LICENSE](LICENSE).

Employee, department and role management: a .NET Web API in a layered architecture, with an Angular client.

## Stack

- `API/`: .NET 7 Web API with Swagger, Entity Framework Core and SQLite
- `Core/`: entities (Employee, Department, Role) and repository interfaces
- `Infrastructure/`: the database context, seed data and repositories
- `Client/`: Angular 15 app with the employee list

## Run locally

```bash
cd API
dotnet run        # Swagger UI is available in Development
```

```bash
cd Client
npm install
npm start         # Angular dev server on http://localhost:4200
```

## License

Copyright © 2024-2026 Miloš Milinkov. All rights reserved.

This project is proprietary and **not** open source. No licence is granted to use, copy, modify, deploy or distribute it. See [LICENSE](LICENSE) for the full terms. For permission requests, contact milos300399@gmail.com.

Security issues: see [SECURITY.md](SECURITY.md).
