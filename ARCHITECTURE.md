# GameHub architecture

This document describes the observed structure of the private GameHub application. It is an architectural overview.

## Component diagram

```mermaid
flowchart TB
    subgraph Client["Browser"]
        Pages["HTML pages<br/>home · profile · settings · game menus"]
        Shared["Shared browser utilities<br/>socket · chat · cookies · UI"]
        BoardGames["Drop 4 and SinkEm clients"]
        Arcade["Pig Launch and Slice World clients"]
        Pages --> Shared
        Pages --> BoardGames
        Pages --> Arcade
        BoardGames --> Shared
    end

    subgraph Server["Node.js application"]
        Express["Express<br/>static files + HTTP routes"]
        SocketIO["Socket.IO event handlers"]
        Loader["Game module loader"]
        Drop4["Drop 4 module"]
        SinkEm["SinkEm module"]
        AI["Drop 4 AI<br/>minimax + alpha-beta"]
        Express --> Loader
        SocketIO --> Loader
        Loader --> Drop4
        Loader --> SinkEm
        Express --> AI
    end

    Database[("PostgreSQL<br/>Prisma Client")]
    Stream["Stream Chat service"]

    Pages -->|"HTTP"| Express
    Shared <-->|"Socket.IO events"| SocketIO
    Express --> Database
    SocketIO --> Database
    Express <-->|"channel/user operations"| Stream
    Shared <-->|"chat SDK"| Stream
```

## Responsibilities

### Browser application

The frontend is organized as static HTML pages with CSS and JavaScript. Game-specific pages and logic live under `FrontEnd/games/`; common browser behavior is grouped in `FrontEnd/games/commonLogic/`. The page collection includes authentication, a game hub, profile/settings pages, game menus, game screens, and leaderboard screens.

Slice World renders its game loop on an HTML canvas and handles mouse and touch input. The board-game clients use the shared Socket.IO utility to exchange room and game events.

### HTTP and realtime server

`BackEnd/server.js` creates the Express application and HTTP server, serves frontend files, registers account/profile routes, and configures Socket.IO. The same process owns room lifecycle and event handling, including create/join, move processing, state sync, leaderboard requests, and disconnect/leave cleanup.

### Game module boundary

At startup, `BackEnd/games/index.js` scans game subdirectories for an `index.js` module. A module can expose a name, initial state, action validation/application, result detection, optional HTTP registration, and optional initialization. The current room-oriented modules are Drop 4 and SinkEm.

The generic move path loads the room's game type, validates the requested action, applies it, persists the resulting board, broadcasts the updated state, and checks for a result. SinkEm also has dedicated placement/attack event paths.

### AI

The backend Drop 4 AI exposes a suggestion endpoint. Its search uses minimax with alpha-beta pruning, a board-position scoring heuristic, a preference for center columns, and explicit immediate-win / immediate-block checks. A separate browser-side Connect 4 agent also exists; this showcase does not assume every single-player screen uses the backend endpoint.

### Persistence and integrations

Prisma models PostgreSQL data for users, rooms, room participants, messages, and per-game leaderboards. A room stores its board as JSON, along with its game type, visibility, scores, and participant count.

Stream Chat is used for room conversations. The server creates a channel when it creates a game room; the browser chat utility initializes the Stream client when the required key, user ID, and token are available.

## Game request flow

```mermaid
flowchart LR
    Action["Player action"] --> Event["Socket.IO event"]
    Event --> Auth["Resolve connected user / room participant"]
    Auth --> Game["Select room game module"]
    Game --> Validate{"Action valid?"}
    Validate -->|"No"| Error["Return action error"]
    Validate -->|"Yes"| Apply["Apply action to current state"]
    Apply --> Persist["Persist room board with Prisma"]
    Persist --> Broadcast["Broadcast synchronized state"]
    Broadcast --> Result{"Game over?"}
    Result -->|"Yes"| End["Broadcast result / update score"]
    Result -->|"No"| Continue["Wait for next action"]
```

This flow represents the design in the current implementation; it does not imply transactional guarantees or benchmarked response times.

