# GameHub interaction timelines

These sequence diagrams show the order of representative interactions in the current implementation. They are **logical timelines, not measured durations**; no latency or service-level target is claimed.

## Create and join a multiplayer room

```mermaid
sequenceDiagram
    autonumber
    actor Host
    participant UI as Browser game UI
    participant WS as Socket.IO server
    participant Game as Game module
    participant DB as PostgreSQL / Prisma
    participant Chat as Stream Chat
    actor Guest

    Host->>UI: Choose game and create room
    UI->>WS: create-game(gameType)
    WS->>Game: Resolve module and request initial state
    Game-->>WS: Initial board/state
    WS->>DB: Create room and HOST participant
    WS->>Chat: Create room channel
    WS-->>UI: game-created(roomId, role)
    WS-->>UI: sync-board(initialState)

    Guest->>UI: Select or open room
    UI->>WS: join-game(roomId)
    WS->>DB: Read room and participant state
    WS->>DB: Add guest participant / assign role
    WS-->>UI: game-joined(roomId, role, gameType)
    WS-->>UI: sync-board(currentState)
    UI->>WS: ready-for-sync(roomId)
    WS-->>UI: sync-board(currentState)
```

Room participation and channel setup are separate services: Socket.IO handles game state and room presence, while Stream Chat handles chat messages.

## Turn-based board move

```mermaid
sequenceDiagram
    autonumber
    actor Player
    participant UI as Browser game UI
    participant WS as Socket.IO server
    participant Game as Game module
    participant DB as PostgreSQL / Prisma
    actor Opponent

    Player->>UI: Select a legal move
    UI->>WS: make-move(roomId, action)
    WS->>DB: Load current board and game type
    WS->>DB: Resolve participant role
    WS->>Game: Validate action and turn
    alt Invalid action or wrong turn
        WS-->>UI: action-error
    else Valid action
        WS->>Game: Apply action
        Game-->>WS: Updated board
        WS->>DB: Persist updated board
        WS-->>Player: sync-board(updated board)
        WS-->>Opponent: sync-board(updated board)
        WS-->>Opponent: opponent-move(action)
        WS->>Game: Check result
        opt Win or draw
            WS->>DB: Update room score when applicable
            WS-->>Player: game-over(result)
            WS-->>Opponent: game-over(result)
        end
    end
```

SinkEm uses dedicated `place-ships` and `attack` events for ship placement and attacks; these also validate participant permissions, persist the state, and emit synchronized board/result events.

## Request a Drop 4 AI suggestion

```mermaid
sequenceDiagram
    autonumber
    actor Player
    participant UI as Drop 4 client
    participant HTTP as Express API
    participant AI as Drop 4 AI

    Player->>UI: Request or trigger AI move
    UI->>HTTP: POST /api/drop4/suggest(board, player, depth?)
    HTTP->>AI: suggestMove(board, currentPlayer, options)
    AI-->>HTTP: Suggested column
    HTTP-->>UI: JSON { column }
    UI-->>Player: Present/apply suggested move
```

The AI checks for immediate wins and blocks, then searches candidate moves with minimax.

## Leave or disconnect cleanup

```mermaid
sequenceDiagram
    autonumber
    actor Player
    participant UI as Browser
    participant WS as Socket.IO server
    participant Timer as In-process cleanup timer
    participant DB as PostgreSQL / Prisma

    Player->>UI: Leave room or lose connection
    UI->>WS: leave-game(roomId) or socket disconnect
    WS->>Timer: Schedule delayed cleanup
    Note over Timer: Grace period allows a quick reconnect
    alt Player reconnects before timeout
        Player->>WS: Reconnect / rejoin
        WS->>Timer: Skip or cancel applicable cleanup
    else Player remains disconnected
        Timer->>DB: Reconcile presence and participant state
        opt Room has no remaining participants
            Timer->>DB: Delete room data
        end
    end
```

Cleanup uses in-process timers and server memory in the current architecture; those mechanisms are not a distributed coordination system.
