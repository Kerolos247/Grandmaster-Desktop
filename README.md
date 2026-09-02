# Grandmaster Desktop


An advanced, full-featured WPF Desktop Chess Platform integrated with a custom Minimax AI Engine, Stockfish Integration, and real-time multiplayer capabilities powered by ASP.NET Core SignalR.

---

## Demo & Video Showcases

Watch the live demonstration of the real-time features, AI capabilities, and gameplay mechanics:

* 🎥 **[Watch Demo Video 1 (Real-time Gameplay & Features)](https://drive.google.com/file/d/1ra1CiaMX7S8Nhb1H4KYDz1iAk98rLVug/view?usp=drive_link)**
* 🎥 **[Watch Demo Video 2 (AI Features & Hint System)](https://drive.google.com/file/d/1awvxAaUxd_51NbyxgjyDpj03w9swuWXf/view?usp=drive_link)**

---

## Key Features

### Game Modes
* **Online Multiplayer:** Low-latency real-time matchmaking and friend duels using SignalR.
* **Offline Player vs. AI:** Play against an intelligent bot with dynamic difficulty scaling (from Beginner to Grandmaster).
* **Local Pass & Play:** Offline 2-player mode on the same device.

### AI Engine & Interactive Coaching
* **Custom Minimax Core:** Built from scratch using Alpha-Beta Pruning, board evaluation heuristics, and best-move search algorithms.
* **Interactive AI Coach Mode:** Assists players during offline matches against the computer by guiding strategic decision-making, offering tactical insights, and helping users improve their overall gameplay.
* **Real-time AI Hint System:** Provides instant move recommendations and optimal tactical suggestions on demand.
* **Non-Blocking Asynchronous AI Execution:** Offloads heavy AI depth calculations to background threads using async/await and task-based parallelism, guaranteeing a 100% responsive, freeze-free UI during intense computations.
* **Event-Driven Evaluation Bar:** Recalculates engine position scores strictly upon move execution rather than continuously polling, saving massive CPU cycles during idle turns.
* **Stockfish Integration:** Connected via the UCI Protocol for precision analysis and evaluation.

### Full Chess Logic & Rules
* Strict adherence to standard FIDE chess rules, including En Passant, Castling, Pawn Promotion, Checkmate, and Stalemate detection.

### Rich User Experience & Audio-Visuals
* **Audio Feedback:** Custom sound effects for regular moves.
* **Visual Highlights:** Dynamic UI alerts for Check and Checkmate states.
* **Move History & Review:** Complete history tracking with the ability to step back through previous moves to review missed actions.

---

## Architecture & Tech Stack

* **Desktop Frontend:** C# | WPF (.NET)
* **Event-Driven Performance Optimization:** Utilizes lightweight C# events and delegates to trigger board state validations (Check/Checkmate detection) and Evaluation Bar updates exclusively when a valid move is played. This completely eliminates CPU-heavy polling loops and idle background computations.
* **Asynchronous Processing:** Asynchronous programming model (async/await, Task) to isolate engine computation from the WPF UI dispatch thread.
* **Backend API:** ASP.NET Core Web API
* **Real-time Communication:** ASP.NET Core SignalR (WebSockets)
* **Engine Protocol:** Universal Chess Interface (UCI) for Stockfish integration
* **Algorithms:** Minimax Engine with Alpha-Beta Pruning & Positional Heuristic Evaluation

---

## Project Status

> **Note:** This project is actively under development. Source code optimization and refactoring are in progress. Source code will be fully published upon the initial stable release.

---

## License

This project is open-source under the MIT License.
