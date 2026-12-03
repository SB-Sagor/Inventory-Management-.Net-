# Inventory Management System (ASP.NET Core Web API)

A robust, scalable RESTful Web API for managing product inventory, built with **ASP.NET Core (.NET 10)**, **Entity Framework Core**, and **PostgreSQL**. The project follows a clean layered architecture utilizing the Repository Pattern, Data Transfer Objects (DTOs), Dependency Injection, and ASP.NET Core Identity for authentication and authorization.

---

## <img width="1470" height="798" alt="SCR-20261203-rjwq" src="https://github.com/user-attachments/assets/b78e24d7-a502-4a90-b040-76edbd629074" />
 Tech Stack

- **Framework:** ASP.NET Core Web API (.NET 10)
- **Database:** PostgreSQL
- **ORM:** Entity Framework Core (`Npgsql.EntityFrameworkCore.PostgreSQL`)
- **Authentication & Authorization:** ASP.NET Core Identity
- **Architecture:** Layered Architecture (Controllers, Services, Repositories, DTOs, Models)
- **API Documentation:** Swagger / OpenAPI

---
<img width="1280" height="714" alt="image" src="https://github.com/user-attachments/assets/6a757362-9715-4b74-aa56-4eabcc24caa9" />

## 📂 Project Structure

```text
InventoryManagement/
├── Controllers/        # API endpoints handling HTTP requests and responses
├── Data/               # InventoryDbContext and database configurations
├── DTOs/               # Data Transfer Objects for request/response payloads
├── Models/             # Domain entities (e.g., Product, ApplicationUser)
├── Repositories/       # Data access logic abstracting EF Core operations
├── Services/           # Business logic layer
├── Migrations/         # EF Core database schema migrations
├── appsettings.json    # Application configuration and connection strings
└── Program.cs          # Dependency Injection container and middleware pipeline
