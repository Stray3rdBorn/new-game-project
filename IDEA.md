# Game Idea: Zone Shootout

## What it is

A turn-based PvP penalty shootout with a shrinking and growing goal.
Two players alternate between shooter and keeper. Each player has their
own zone count. Scoring grows your zones. Saving shrinks them. The
player with more goals after five rounds wins. Tied goes to sudden
death.

## The pitch in one line

A penalty shootout where success widens your options and failure
narrows them, and the goal you face is the one you built.

## The five zones

From the shooter's view, the goal has five target zones:

- Far left (low corner)
- Mid left
- Center
- Mid right
- Far right (low corner)

When a player's zone count is 3, the mid-left and mid-right zones are
removed. Only far-left, center, and far-right remain.

The floor is 2 zones. The ceiling is 5 zones.

## The loop

One round has both players shoot and both players keep. Start both at 3.

**Phase 1 — Player A shoots**

- A picks a zone from A's shooting zones. B picks a zone from B's keeping zones.
- Match = save. Mismatch = goal.
- Update for the next round:
  - A scores: A's shooting zones +1, B's keeping zones +1.
  - A misses: A's shooting zones −1, B's keeping zones −1.

**Phase 2 — Player B shoots**

- B picks from B's shooting zones. A picks from A's keeping zones.
- Match = save. Mismatch = goal.
- Update for the next round:
  - B scores: B's shooting zones +1, A's keeping zones +1.
  - B misses: B's shooting zones −1, A's keeping zones −1.

After Phase 2, the round is complete. Both players have shot once and kept once. Repeat for 5 rounds, then sudden death if tied.

## The zone rules

Every player has two zone counts: shooting zones and keeping zones. Both start at 3.

| Event          | Shooter's shooting zones | Keeper's keeping zones |
| -------------- | ------------------------ | ---------------------- |
| Shooter scores | +1                       | +1                     |
| Shooter misses | −1                       | −1                     |

- Floor is 2. Ceiling is 5.
- Going past 5 stays at 5. Going below 2 stays at 2.
- Zones carry into the next round and into sudden death. No reset.
- Sudden death uses the current counts.

Why it works: when A scores, A gets more shooting zones (more places to hide, easier to score) and B gets more keeping zones (more places to cover, harder to save). The same event widens both sides. When A misses, both narrow. The numbers move together, so the goal is always shifting for both players at the same time.

## My reasoning

More zones means more places to hide the shot, which makes the
keeper's guess harder. Fewer zones means the keeper has fewer places
to cover, which makes the save easier.

So the shooter wants to keep scoring to widen their own options.
The keeper wants to keep saving to narrow their own options for the
next time they keep. Both players are chasing the same thing from
opposite sides: a zone count that favors them in their current role.

The zone count is per player, so the game state is two numbers, not
one. That is the whole twist.

## Features for v1

- Two players, turn-based, hidden simultaneous picks.
- Per-player zone count, floor 2, ceiling 5.
- Five rounds plus sudden death.
- Single-player mode: AI keeper picks randomly, or weighted by
  the shooter's history after a few rounds.
- Server holds all state. Clients only send picks and render.
- Finished matches saved to the database with win/loss record.
- Simple auth: display name or username/password.

## What v1 does not include

- No real-time action. Turn-based only.
- No graphics beyond a ball swiping to a zone and a click on a zone.
- No ranking, no matchmaking beyond join-by-code.
- No scoring twists beyond goals.
