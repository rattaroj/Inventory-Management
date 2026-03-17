# Inventory Service

A RESTful Inventory Management API built with .NET 10, following Clean Architecture and CQRS patterns.

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | ASP.NET Core 10 |
| ORM | Entity Framework Core 10 |
| Database | PostgreSQL (via Npgsql) |
| CQRS | MediatR 14 |
| Validation | FluentValidation 8 |
| Mapping | Mapster 7 |
| Error Handling | ErrorOr 2 |
| API Docs | Scalar + OpenAPI |
| Logging | Serilog |
| Caching | StackExchange.Redis |
| Resilience | Polly 8 |

## Architecture

Clean Architecture with 4 layers:

```
Inventory.Domain          ← Entities, Events, Exceptions (no dependencies)
Inventory.Application     ← CQRS Handlers, Interfaces, Behaviors
Inventory.Infrastructure  ← EF Core, Repositories, PostgreSQL
Inventory.API             ← Controllers, Middlewares, DI setup
```

### Dependency Flow

```
API → Application → Domain
Infrastructure → Application → Domain
```

### CQRS Pipeline (MediatR)

Every request flows through:

```
Request → LoggingBehavior → ValidationBehavior → Handler
```

## Project Structure

```
backend/
├── Inventory.API/
│   ├── Controllers/
│   │   └── ProductController.cs
│   ├── Middlewares/
│   │   └── GlobalExceptionHandler.cs
│   └── Common/
│       └── ApiResponse.cs
├── Inventory.Application/
│   ├── Features/
│   │   └── Products/
│   │       ├── Commands/CreateProduct/
│   │       └── Queries/GetProductById, GetProductList/
│   ├── Interfaces/
│   │   ├── IProductRepository.cs
│   │   └── IUnitOfWork.cs
│   └── Common/Behaviors/
│       ├── ValidationBehavior.cs
│       └── LoggingBehavior.cs
├── Inventory.Domain/
│   ├── Entities/
│   │   ├── BaseEntity.cs
│   │   └── Product.cs
│   ├── Events/
│   │   ├── IDomainEvent.cs
│   │   └── ProductCreatedEvent.cs
│   └── Exceptions/
│       └── NotFoundException.cs
└── Inventory.Infrastructure/
    └── Persistence/
        ├── AppDbContext.cs
        ├── AppDbContextFactory.cs
        ├── Configurations/
        └── Repositories/
```

## Getting Started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- [PostgreSQL](https://www.postgresql.org/)

### Setup

1. **Clone the repository**
   ```bash
   git clone <repo-url>
   cd ln-inventory
   ```

2. **Configure connection string** in `backend/Inventory.API/appsettings.json`
   ```json
   {
     "ConnectionStrings": {
       "DefaultConnection": "Host=localhost;Database=inventory;Username=postgres;Password=your_password"
     }
   }
   ```

3. **Apply migrations**
   ```bash
   cd backend
   dotnet ef database update --project Inventory.Infrastructure --startup-project Inventory.API
   ```

4. **Run the API**
   ```bash
   cd Inventory.API
   dotnet run
   ```

5. **Open API docs** at `https://localhost:{port}/scalar`

## API Endpoints

### Products

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/product` | Get all products |
| `GET` | `/api/product/{id}` | Get product by ID |
| `POST` | `/api/product` | Create a new product |

### Request / Response

**POST** `/api/product`
```json
{
  "name": "Product A",
  "price": 99.99
}
```

**Response**
```json
{
  "success": true,
  "message": null,
  "data": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "errors": null
}
```

## Error Handling

All errors return a consistent `ApiResponse` shape:

```json
{
  "success": false,
  "message": "Validation failed",
  "data": null,
  "errors": [
    "Name must not be empty.",
    "Price must be greater than 0."
  ]
}
```

| HTTP Status | Cause |
|---|---|
| `400` | Validation error |
| `404` | Resource not found |
| `401` | Unauthorized |
| `500` | Unexpected server error |

## Roadmap

- [ ] Stock quantity management
- [ ] Stock movement history
- [ ] Low stock alerts
- [ ] Product categories
- [ ] Update / Delete product
- [ ] Pagination & search
- [ ] Reserve stock (prevent overselling)
- [ ] Authentication & authorization
- [ ] Bulk import (CSV)
- [ ] Multi-warehouse support
