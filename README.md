# GameHub

> **A browser-based game hub combining casual games, multiplayer rooms, persistent player records, and real-time interaction.**

**Showcase repository:** this repository contains project documentation only. The application source is private and is intentionally not included.

| | |
|---|---|
| Project type | Full-stack web application |
| Client | HTML, CSS, JavaScript (ES modules), Canvas |
| Server | Node.js, Express, Socket.IO |
| Persistence | PostgreSQL with Prisma ORM |
| Integrations | Stream Chat |
| Live demo | [gamehub-ikpr.onrender.com](https://gamehub-ikpr.onrender.com) |
| Status | Academic/team project; demo availability may change |

> **Before publishing:** add approved screenshots and confirm the license/asset permissions. No performance result or production-readiness claim is made here.

## What it does

GameHub brings several games and shared player features together behind one browser-based experience. Players can create an account, browse the game hub, play arcade or board games, track game results, and—where supported—join multiplayer rooms and see game state updates in real time.

## Highlights

- **Four playable experiences:** Drop 4, SinkEm, Pig Launch, and Slice World.
- **Multiplayer room flow:** server-loaded Drop 4 and SinkEm game modules support room creation/joining, player roles, persisted board state, and Socket.IO updates.
- **Single-player Drop 4:** includes a computer opponent backed by a minimax search with alpha-beta pruning.
- **Room chat integration:** Stream Chat channels are created for game rooms; shared client utilities connect chat and socket-based game UI.
- **Player records:** profiles, game totals, personal bests/wins, and game-specific leaderboards are represented in the application and database.
- **Game-specific interaction:** SinkEm includes ship placement and attacks; Slice World uses a canvas-based pointer/touch loop; the site also includes theme controls.
- **Extensible game modules:** the backend discovers game modules on the Backend and uses a common state/action/result interface.

## Game catalog

| Game | Experience | Notable implementation |
|---|---|---|
| **Drop 4** | Turn-based board game; multiplayer rooms and a single-player option | Server-side move validation/state handling; separate AI endpoint and minimax + alpha-beta search |
| **SinkEm** | Turn-based naval grid game in multiplayer rooms | Ship-layout validation, attacks, hit/sunk results, and game-state synchronization |
| **Pig Launch** | Arcade-style score game | Standalone game flow and leaderboard score updates |
| **Slice World** | Canvas arcade game with pointer/touch input | Animation loop, swipe/slice input, shield/frenzy UI, and leaderboard score updates |

The shared room lifecycle currently loads the Drop 4 and SinkEm backend modules. Pig Launch and Slice World are presented as their own play pages and submit scores to leaderboards; this showcase does not claim that they use the multiplayer room system.

## Architecture at a glance

```mermaid
flowchart LR
    Browser["Browser UI<br/>HTML · CSS · JavaScript"]
    API["Express server<br/>static pages + HTTP endpoints"]
    Realtime["Socket.IO<br/>rooms · moves · presence"]
    Modules["Game modules<br/>Drop 4 · SinkEm"]
    AI["Drop 4 AI<br/>minimax + alpha-beta"]
    DB[("PostgreSQL<br/>via Prisma")]
    Chat["Stream Chat"]

    Browser -->|"HTTP / game pages"| API
    Browser <-->|"Socket events"| Realtime
    API --> Realtime
    Realtime --> Modules
    Modules --> DB
    API --> DB
    Browser -->|"AI suggestion request"| API
    API --> AI
    Browser <-->|"room chat"| Chat
    API -->|"room channel lifecycle"| Chat
```

See [Architecture](ARCHITECTURE.md), [Interaction timelines](SEQUENCES.md), and the [Data model](DATA_MODEL.md) for fuller diagrams and notes.

## Technology

- **JavaScript / Node.js (ES modules)** for browser and server logic
- **Express 5** for HTTP routes and serving the frontend
- **Socket.IO** for multiplayer events and live room updates
- **PostgreSQL + Prisma** for users, rooms, participants, messages, and leaderboard records
- **Stream Chat** for room chat
- **bcrypt** for password hashing
- **Vite** for building the browser Stream Chat bundle

## Quality and verification

The private project includes small game-focused scripts: a Drop 4 AI move-check script and a Socket.IO SinkEm simulation to server as useful development aids to test for certain behaviors.


## Running the application

This showcase repository is **not the application source** and therefore the only way to run the platform would be to visit our [website!](https://gamehub-ikpr.onrender.com)

## Project context and contribution

This was a four-person team project. I led the other three teammates. Two teammates focused on the frontend; one teammate and I worked on the backend. The application was developed collaboratively, so this showcase does not claim that I individually authored the entire project. I merely insured we met all our sprint objectives and that the development of the platform went as planned and smoothly.

## Documentation

- [Architecture and component responsibilities](ARCHITECTURE.md)
- [Interaction / sequence diagrams](SEQUENCES.md)
- [Database entities and relationships](DATA_MODEL.md)

