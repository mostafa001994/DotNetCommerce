# DotNetCommerce

Enterprise E-Commerce Backend API built with ASP.NET Core, C#, Clean Architecture, and modern .NET technologies.

## Overview

DotNetCommerce is a modular e-commerce backend designed to demonstrate professional backend development practices using the .NET ecosystem.

The project follows Clean Architecture principles and a Modular Monolith approach to maintain separation of concerns, scalability, and maintainability.

## Architecture

The solution is organized into the following projects:

| Project | Responsibility |
|---|---|
| DotNetCommerce.Api | HTTP API and application entry point |
| DotNetCommerce.Application | Use cases and application logic |
| DotNetCommerce.Domain | Business entities and domain rules |
| DotNetCommerce.Infrastructure | Database and external integrations |
| DotNetCommerce.Shared | Shared abstractions and utilities |
| DotNetCommerce.UnitTests | Unit tests |
| DotNetCommerce.IntegrationTests | Integration tests |

## Planned Modules

- Identity and Access Management
- Product Catalog
- Pricing
- Inventory
- Shopping Cart
- Order Management
- Payment
- Shipping
- Notifications
- Reporting
- Audit Logging

## Technology Stack

- C#
- .NET 10
- ASP.NET Core Web API
- Entity Framework Core
- SQL Server
- Redis
- JWT Authentication
- RabbitMQ
- Hangfire
- SignalR
- Serilog
- xUnit
- Docker

Technologies will be introduced incrementally as the project evolves.

## Development Principles

- Clean Architecture
- Modular Monolith
- SOLID Principles
- Dependency Inversion
- Separation of Concerns
- Domain-Driven Design concepts
- Automated Testing
- API Design Best Practices

## Getting Started

The project requires the .NET 10 SDK.

Restore dependencies:

```bash
dotnet restore
```

Build the solution:

```bash
dotnet build
```

Run tests:

```bash
dotnet test
```

## Project Status

Currently in the initial solution and architecture setup phase.

## License

This project is currently intended for educational and portfolio purposes.