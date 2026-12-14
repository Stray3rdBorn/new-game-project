# New Game Project

## Brainstorming and designing phase

> Work in progress.

## Target stack

| Layer            | What it does                              | C# tool                            |
| ---------------- | ----------------------------------------- | ---------------------------------- |
| Game client      | Runs on the PC, renders, handles input    | Unity                              |
| Game server      | Authoritative state, matchmaking, scoring | ASP.NET Core                       |
| Database         | Players, scores, sessions                 | EF Core + SQLite/Postgres          |
| Realtime channel | Push updates to the client                | SignalR (WebSockets, C#'s version) |
| Auth             | Who is this player                        | ASP.NET Identity or JWT            |
| Deployment       | Run it somewhere                          | Docker, or a VPS                   |

## The shape

| Part        | What it does                                          |
| ----------- | ----------------------------------------------------- |
| Lobby       | Players create or join a game by code                 |
| Match       | Two players, turn order, move validation              |
| State       | The server owns the board; the client only renders it |
| Realtime    | SignalR pushes the updated board to both players      |
| Persistence | Finished games and win/loss record in the database    |
| Auth        | Username/password, or just a display name             |

## Goals

1. Existing game with a twist
2. A unique game
3. Backend server must exist
4. PvP (player vs player)
5. Singple player option vs AI (or not)
