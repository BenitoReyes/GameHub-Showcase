# GameHub data model

The diagram reflects the Prisma schema in the private source repository. It is a logical summary; field types and constraints are abbreviated for readability.

```mermaid
erDiagram
    USER {
        string id PK
        string username UK
        string password
        datetime createdAt
        int totalGames
        int totalWins
    }

    ROOM {
        string id PK
        string hostId FK
        boolean isPublic
        datetime createdAt
        json board
        int redScore
        int blueScore
        int inRoom
        string gameType
    }

    ROOM_PARTICIPANT {
        int id PK
        string userId FK
        string roomId FK
        enum permission
        datetime joinedAt
    }

    MESSAGE {
        int id PK
        string roomId FK
        string senderId FK
        string text
        datetime timestamp
    }

    LEADERBOARD {
        int id PK
        string gameType
        string userId FK
        int wins
        datetime updatedAt
    }

    USER ||--o{ ROOM : hosts
    USER ||--o{ ROOM_PARTICIPANT : participates
    ROOM ||--o{ ROOM_PARTICIPANT : contains
    ROOM_PARTICIPANT ||--o{ MESSAGE : sends
    USER ||--o{ LEADERBOARD : earns
```

## Relationship notes

- A `User` can host multiple rooms; `Room.hostId` references the host.
- `RoomParticipant` connects users to rooms and records a `HOST`, `PLAYER`, or `SPECTATOR` permission. A user-room pair is unique.
- `Message` references a participant using the composite `(senderId, roomId)` relationship, so the sender is modeled as a member of that room.
- `Leaderboard` stores a per-game record for a user. `(gameType, userId)` is unique.
- `Room.board` is JSON so each game module can persist its own state shape.
- `Room.inRoom` is a stored count; the server also tracks active sockets/presence in process memory and periodically reconciles the count.

## Schema and implementation distinction

The schema models `Message`, but chat is also integrated with Stream Chat. Do not imply that every chat message is persisted in the Prisma `Message` table without confirming the actual message path. The current server includes a Socket.IO `chat-message` event as well as a Stream Chat browser integration.
