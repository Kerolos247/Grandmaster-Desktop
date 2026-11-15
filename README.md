# ♟️ Grandmaster Desktop - Backend API

A robust, real-time multiplayer chess backend built with **.NET 10** and **ASP.NET Core**. Designed using a **Modular Monolith** architecture to ensure clean separation of concerns across authentication, matchmaking, real-time gameplay, and daily puzzles.

> **⚠️ Note on Project Scope:** 
> This repository is dedicated **exclusively to the Backend API**. The primary goal of this repository is to showcase strong backend engineering skills, clean architecture (Modular Monolith), and real-time system design. The WPF desktop client shown in the demo videos below is intentionally kept in a separate, private repository.

## 🎥 Demos (Showcasing Backend + Client Integration)

* 🎥 [**Watch Demo Video 1 (Real-time Gameplay & Features)**](https://drive.google.com/file/d/1ra1CiaMX7S8Nhb1H4KYDz1iAk98rLVug/view?usp=drive_link)
* 🎥 [**Watch Demo Video 2 (AI Features & Hint System)**](https://drive.google.com/file/d/1awvxAaUxd_51NbyxgjyDpj03w9swuWXf/view?usp=drive_link)

## ✨ Key Features

* 🏗️ **Modular Monolith Architecture:** The system is divided into isolated domains (`Auth`, `Matches`, `Multiplayer`, `Puzzles`), each maintaining its own data layer and communicating through shared contracts.
* ⚡ **Real-Time Multiplayer Engine:** Powered by **SignalR**, utilizing thread-safe collections for robust game room state management, dynamic user connection tracking, and live move broadcasting.
* 🔐 **Strict Session Control:** JWT-based authentication integrated with SignalR to enforce single-device logins. If a user logs in from a new device, the previous session receives a real-time "force logout" event.
* 🧩 **Puzzle Data Pipeline:** An efficient data-seeding pipeline using **Entity Framework Core** that streams and parses thousands of FEN board states and solution sequences from CSV datasets directly into the database.
* 🤖 **AI Ready:** Designed to support client-side integrations with **Stockfish UCI** and custom **Minimax (Alpha-Beta Pruning)** AI opponents.
* 🐳 **Containerized Infrastructure:** Database setup is fully containerized using **Docker Compose** with automated health checks for a seamless development experience.

## 🛠️ Tech Stack

* **Framework:** .NET 10 / ASP.NET Core Web API
* **Database:** PostgreSQL
* **ORM:** Entity Framework Core (EF Core)
* **Real-Time:** SignalR
* **Security:** ASP.NET Core Identity, JWT Bearer Authentication
* **Infrastructure:** Docker, Docker Compose
* **Documentation:** Swagger / OpenAPI

## 📂 Project Structure

```text
ChessBackend/
├── ChessBackend.Modules.Auth/         # User Identity, JWT Generation, and Session logic
├── ChessBackend.Modules.Matches/      # Match history and player statistics tracking
├── ChessBackend.Modules.Multiplayer/  # SignalR Hubs, Room Management, and Move broadcasting
├── ChessBackend.Modules.Puzzles/      # Chess puzzles logic and CSV data seeding
├── ChessBackend.Shared.Contracts/     # Shared DTOs and interfaces for cross-module communication
└── ChessBackend/                      # API Gateway, App Configuration, and composition root
```

## 🚀 Getting Started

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

## 🧩 Database Seeding (Puzzles)
The application includes a built-in seeder that populates the PostgreSQL database with chess puzzles. On the first run, the `PuzzleSeeder` service will detect if the puzzles table is empty and automatically read and insert the FEN board states from the configured CSV dataset.

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/Kerolos247/ChessBackend/issues).

## 📝 License
This project is licensed under the MIT License.
