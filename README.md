# BotArena — Replayable Robot Duels

Two autonomous bots duel in a replayable arena. Open `game/index.html` in any browser — single file, no build step.

- **PYRO-9** (aggressor): heavy hits, overheats and must vent.
- **AEGIS-7** (tank): shield halves damage, self-repair, counterattacks.
- 12 rounds max, 60-second match clock. KO wins instantly; at round limit higher HP wins; equal HP is a draw.
- Fixed-seed RNG (LCG): same seed replays the exact same duel.
- Spectator leaderboard simulated locally (localStorage), live battle log.

Entry point: `main.ts`. Screenshots in `screenshots/`.
