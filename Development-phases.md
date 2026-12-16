# Zone Shootout — Development Roadmap

## Phase 0: Environment Setup

Before writing game code, set up the local development environment.

- Install the .NET SDK (8 or 9) and verify `dotnet --version`.
- Install Unity Hub and the latest Unity LTS release.
- Set up an IDE (VS Code with C# Dev Kit or JetBrains Rider).
- Initialize two separate projects: an ASP.NET Core Web API for the backend and a Unity 2D project for the client.

Get both build pipelines working before mixing them. Run `dotnet new webapi -n ZoneShootout.Server`, start it, and confirm the blank Unity 2D project compiles without errors.

---

## Phase 1: Realtime Backend Foundation

Start with the server. The game cannot exist without authoritative state.

- Create the ASP.NET Core project and add `Microsoft.AspNetCore.SignalR`.
- Define a `GameHub` class inheriting from `Hub`.
- Add a single temporary hub method to test bidirectional communication.
- Create a minimal HTML test page that connects to the hub using the SignalR JS client.
- Verify that two browser tabs can send and receive messages through the server.

This validates that the realtime channel works before adding any game logic. Keep the HTML test page as a debugging tool throughout early development.

---

## Phase 2: Authoritative Game State

Move the rules to the server. Clients should never decide game outcomes.

- Create a `PlayerState` model with `ShootingZones` and `KeepingZones`, both starting at 3, clamped between 2 and 5.
- Create a `Match` model holding both `PlayerState` instances, current phase (Player A shooting vs Player B shooting), round number, scores, and whether the match is in sudden death.
- Create a `Lobby` service that tracks active matches by join code.
- Add Hub methods:
  - `CreateGame()` — returns a generated join code
  - `JoinGame(string code)` — attaches the second player
  - `SubmitPick(int zone)` — records a player's secret pick
- Hold incoming picks privately on the server. Only resolve the turn when both players have submitted.
- Implement the zone update rules:
  - Shooter scores: shooter's `ShootingZones` +1, keeper's `KeepingZones` +1
  - Shooter misses: shooter's `ShootingZones` -1, keeper's `KeepingZones` -1
- Handle phase transitions: Phase 1 (A shoots), Phase 2 (B shoots), next round.
- After 5 rounds, switch to sudden death if scores are tied. Sudden death continues with current zone counts.

At this point, two browser tabs using the HTML test page can play a complete match end to end.

---

## Phase 3: Data Persistence

Persist match history so the game has long-term state.

- Add EF Core and SQLite to the backend project.
- Define entities:
  - `Player` (Id, Name, Wins, Losses)
  - `MatchRecord` (Id, WinnerId, ScoreA, ScoreB, PlayedAt)
- Add a `MatchRecord` when a match completes.
- Create a `GET /api/leaderboard` endpoint returning top players.

Verify persistence by playing a match, restarting the server, and confirming the leaderboard still contains the result.

---

## Phase 4: Authentication

Give players persistent identities so stats and matches belong to someone.

- Add ASP.NET Identity or a lightweight JWT authentication setup.
- Add register and login endpoints.
- Require authenticated connections on `GameHub`.
- Associate `Match` and `MatchRecord` entries with player IDs rather than display names.

Test by creating two accounts, playing a match, and checking that both accounts have separate win/loss records.

---

## Phase 5: Unity Client

Build the frontend against the already working backend.

- Create the Unity 2D project and add `Microsoft.AspNetCore.SignalR.Client` via NuGet.
- Build the connection manager that connects to the SignalR hub.
- Implement UI screens:
  - Login / Register
  - Create Game / Join by Code
  - Match screen: render available zones (5, 3, or 2 based on current zone count), allow clicking a zone to submit pick, show waiting state until opponent submits
  - Result state: goal or save, updated scores, updated zone counts
  - Match end: win/loss and restart option
- Add a simple ball or highlight animation showing the picked zone.

Verify by running two Unity clients against the same server and playing a full match.

---

## Phase 6: Packaging and Deployment

Prepare the project for others to run.

- Publish the backend with `dotnet publish -c Release` as a self-contained Windows executable or Docker image.
- Build the Unity client as a Windows x64 executable.
- Write a `README.md` covering:
  - How to start the backend
  - How to start the client
  - How to connect two players
  - Known limitations
- Optionally deploy the backend to a VPS or a free hosting tier.
- Record a short gameplay GIF for the repository.

The project is ready when someone can clone the repo, follow the README, and play a match without asking questions.
