# Availably – Current Architecture

This describes the simple, folder-based setup we’re using during initial development.

## Project Structure (one assembly)

```
src/Availably.Api/  
├── Controllers/  
│   └── *Controllers for each REST endpoint*  
├── Hubs/  
│   └── AvailabilityHub.cs (SignalR hub for real-time updates)  
├── Entities/  
│   └── Session.cs, Participant.cs, Availability.cs (EF Core models)  
├── Data/  
│   └── AvailablyDbContext.cs + Migrations/ (EF Core code-first)  
├── Services/  
│   └── SessionService.cs, AvailabilityService.cs (business logic)  
├── Controllers/DTOs/  
│   └── Request/Response models for API  
├── wwwroot/  
│   └── index.html (static HTML prototype + JS)  
├── Program.cs  
└── appsettings.json
```

## Key Components

- **Entities / Data**  
  EF Core entity classes define tables and relationships.  
  DbContext wires them up and applies migrations.

- **Services**  
  Plain C# classes that implement the core use cases:
  CreateSession, RegisterParticipant, ToggleAvailability, GetMutualFreeDates.

- **Controllers**  
  Expose REST endpoints. They map HTTP requests to Service calls, returning DTOs.

- **SignalR Hub**  
  AvailabilityHub lets clients join a session group and broadcasts toggles in real time.

- **Static UI**  
  A single HTML page in `wwwroot/` with forms/buttons for each endpoint.

- **Dependency Injection**  
  All Services, DbContext, and SignalR are registered in `Program.cs`.

- **Run & Live-Reload**  
  `dotnet watch run` serves both API and `index.html`, auto-restarting on code changes.