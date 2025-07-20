# Availably – Future (Evolved) Architecture

Once core functionality is stable, evolve into a Clean/Onion-style multi-project solution.

## Solution Layout

```
Availably.sln  
├── src/  
│   ├── Availably.Core/            ← Domain Layer  
│   │   ├── Entities/  
│   │   └── Domain services & exceptions  
│   ├── Availably.Application/     ← Application Layer  
│   │   ├── DTOs/  
│   │   ├── Interfaces/ (IRepositories, IUseCaseHandlers)  
│   │   └── Use-Case Handlers (MediatR or app services)  
│   ├── Availably.Infrastructure/  ← Infrastructure Layer  
│   │   ├── Data/ (DbContext & Migrations)  
│   │   ├── Repositories/ (EF Core impl, external clients)  
│   │   └── Logging, Email, Calendar integrations  
│   └── Availably.Api/             ← Presentation Layer  
│       ├── Controllers/  
│       ├── Hubs/  
│       ├── wwwroot/ (Next.js or static)  
│       └── Program.cs (DI, middleware)  
└── tests/                         ← Test projects for each layer
```

## Cross-Cutting Concerns

- **DTO Mapping**  
  AutoMapper or Mapster to map between Domain models and API DTOs.

- **Validation**  
  FluentValidation in Application layer for request models.

- **Logging & Monitoring**  
  Serilog + Application Insights / Prometheus.

- **Error Handling**  
  Global exception middleware returns consistent error responses.

- **Health Checks**  
  `app.MapHealthChecks("/healthz")` to verify service readiness.

- **Security**  
  JWT or OAuth2; role-based access for hosts vs. participants.

- **Real-time Scaling**  
  Azure SignalR Service or Redis backplane for multi-instance SignalR.

## Workflow

1. Presentation (Controllers / Hubs) invokes Application services  
2. Application services enforce business rules, call repositories  
3. Repositories use DbContext or external API clients  
4. Domain entities remain persistence-agnostic  
5. Cross-cutters (logging, validation) plug into DI

This separation makes tests easier, business logic reusable, and future changes low-impact.