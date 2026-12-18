# Grandmaster Desktop - Backend API

**Backend Repository:** [Kerolos247/ChessBackend](https://github.com/Kerolos247/ChessBackend)  
**WPF Desktop Client Repository:** [Kerolos247/ChessEngine](https://github.com/Kerolos247/ChessEngine)

A robust, real-time multiplayer chess backend built with **.NET 10** and **ASP.NET Core**. Designed using a **Modular Monolith** architecture to ensure clean separation of concerns across authentication, matchmaking, real-time gameplay, and daily puzzles.

**Note:** This repository showcases the backend architecture and API implementation exclusively. The WPF client shown in the demo videos is maintained in a separate repository: [Kerolos247/ChessEngine](https://github.com/Kerolos247/ChessEngine).

## Demos 

* **Watch Demo Video 1 (AI Features & Hint System):** [Google Drive Link](https://drive.google.com/file/d/1ra1CiaMX7S8Nhb1H4KYDz1iAk98rLVug/view?usp=drive_link)

* **Watch Demo Video 2 (Real-time Gameplay & Features):** [Google Drive Link](https://drive.google.com/file/d/1awvxAaUxd_51NbyxgjyDpj03w9swuWXf/view?usp=drive_link)

## Key Features

* **Modular Monolith Architecture:** The system is divided into isolated domains (`Auth`, `Matches`, `Multiplayer`, `Puzzles`), each maintaining its own data layer and communicating through shared contracts.

* **Real-Time Multiplayer Engine:** Powered by **SignalR**, utilizing thread-safe collections for robust game room state management, dynamic user connection tracking, and live move broadcasting.

* **Strict Session Control:** JWT-based authentication integrated with SignalR to enforce single-device logins. If a user logs in from a new device, the previous session receives a real-time "force logout" event.

* **Puzzle Data Pipeline:** An efficient data-seeding pipeline using **Entity Framework Core** that streams and parses thousands of FEN board states and solution sequences from CSV datasets directly into the database.

* **AI Ready:** Designed to support client-side integrations with **Stockfish UCI** and custom **Minimax (Alpha-Beta Pruning)** AI opponents.

* **Containerized Infrastructure:** Database setup is fully containerized using **Docker Compose** with automated health checks for a seamless development experience.

## Tech Stack

* **Framework:** .NET 10 / ASP.NET Core Web API

* **Database:** PostgreSQL

* **ORM:** Entity Framework Core (EF Core)

* **Real-Time:** SignalR

* **Security:** ASP.NET Core Identity, JWT Bearer Authentication

* **Infrastructure:** Docker, Docker Compose

* **Documentation:** Swagger / OpenAPI

## Project Structure

```text
ChessBackend/
├── ChessBackend.slnx
├── docker-compose.yml
├── ChessBackend/                                # Host Web API project
│   ├── Program.cs
│   ├── appsettings.json
│   ├── appsettings.Development.json
│   ├── ChessBackend.csproj
│   └── Properties/
│       └── launchSettings.json
├── ChessBackend.Modules.Auth/                   # Identity and JWT authentication module
│   ├── AuthModuleExtensions.cs
│   ├── Application/
│   ├── Domain/
│   ├── Infrastructure/
│   └── Presentation/Controllers/AuthController.cs
├── ChessBackend.Modules.Matches/                # Match recording, history, and stats module
│   ├── MatchesModuleExtensions.cs
│   ├── Application/
│   ├── Domain/
│   ├── Infrastructure/
│   │   └── Persistence/Migrations/
│   └── Presentation/Controllers/MatchesController.cs
├── ChessBackend.Modules.Puzzles/                # Puzzle retrieval, tracking, and CSV seeder module
│   ├── PuzzlesModuleExtensions.cs
│   ├── Application/
│   ├── Domain/
│   ├── Infrastructure/
│   │   └── Persistence/PuzzleSeeder.cs
│   └── Presentation/Controllers/PuzzleController.cs
└── ChessBackend.Modules.Multiplayer/            # SignalR real-time multiplayer module
    ├── MultiplayerModuleExtensions.cs
    ├── Application/
    ├── Domain/
    ├── Infrastructure/
    └── Presentation/Hubs/ChessHub.cs
```

## Getting Started

### Prerequisites

* [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)

* [Docker Desktop](https://www.docker.com/products/docker-desktop)

### Installation & Setup

1. **Clone the repository:**

   ```bash
   git clone https://github.com/Kerolos247/ChessBackend.git
   cd ChessBackend
   ```

2. **Start the PostgreSQL Database:**
   Use Docker Compose to spin up the database container with the required configuration.

   ```bash
   docker-compose up -d
   ```

3. **Run the API:**
   Navigate to the main API project and start the application.

   ```bash
   cd ChessBackend
   dotnet run
   ```

4. **Explore the API:**
   Once the application is running, open your browser and navigate to the Swagger UI:

   * `http://localhost:5000/swagger`

## Database Seeding (Puzzles)

The application includes a built-in seeder that populates the PostgreSQL database with chess puzzles. On the first run, the `PuzzleSeeder` service will detect if the puzzles table is empty and automatically read and insert the FEN board states from the configured CSV dataset.

> **Note:** The puzzle seeder requires the Lichess puzzle dataset. You can download the latest `lichess_db_puzzle.csv` directly from the [Official Lichess Database](https://database.lichess.org/#puzzles).

## Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/Kerolos247/ChessBackend/issues).

## License

This project is licensed under the MIT License.
