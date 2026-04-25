# Roblox Platformer Learning Path

Build a full-featured platformer game in Roblox (Luau), session by session.

## 📅 Sessions Overview

### Phase 1 — Core Mechanics
1. **Project Setup & First Platform** — Baseplate, spawn, start/finish portals, first jumping platforms
2. **Custom Movement & Jumping** — Full control over physics, variable jump height, coyote time
3. **Checkpoints, Portals & Game States** — State machine (WAITING/RUNNING/FINISHED/DEAD), timer, checkpoints
4. **Hazards, Death & Respawn** — Spikes, pits, crusher platforms, death animation, checkpoint-aware respawn
5. **Timer System & Best Times** — Countdown, DataStore leaderboard, pause menu

### Phase 2 — Coins & Shop
6. **Collectible Coins** — Coin parts, collection mechanics, particles, persistent coin counter
7. **Shop UI & Power-Up Purchase** — 6 power-ups × 3 tiers, purchase flow, coin balance display
8. **Power-Up Effects in Gameplay** — Speed boost, double jump, time bonus, ghost walk, shield

### Phase 3 — Polish & Publish
9. **Leaderboard Persistence & Polish** — Top times, medals, personal best tracking
10. **Level Design & Progression** — 3 levels with increasing difficulty, level selector
11. **Audio & Particle Effects** — Jump/land/coin/death/win sounds, portal effects, confetti
12. **UI Polish & Final HUD** — Unified HUD, smooth state transitions, animated counters
13. **Testing, Bug Finding & Fixing** — Edge cases, race conditions, stress testing
14. **Publishing & Community** — Thumbnails, descriptions, mobile controls, sharing
15. **Iterate & Grow** — Analytics, feedback, roadmap for future updates

---

## 🗂️ Repository Structure

```
roblox-platformer/
├── README.md              ← This file
├── sessions/
│   ├── 01-project-setup.md
│   ├── 02-movement.md
│   ├── 03-checkpoints.md
│   ├── 04-hazards.md
│   ├── 05-timer.md
│   ├── 06-coins.md
│   ├── 07-shop.md
│   ├── 08-powerups.md
│   ├── 09-leaderboard.md
│   ├── 10-levels.md
│   ├── 11-audio.md
│   ├── 12-ui-polish.md
│   ├── 13-testing.md
│   ├── 14-publishing.md
│   └── 15-iterate.md
└── REFLECTION.md          ← Written after completing the journey
```

---

## 🎮 What You Build

A complete precision platformer with:
- ⏱️ **Timer-based runs** — finish before time runs out or respawn
- 🪙 **Coin system** — collect and spend on power-ups
- 🛒 **Shop** — 6 power-ups (speed boost, double jump, time bonus, coin magnet, ghost walk, shield)
- 🏆 **Leaderboard** — persistent best times via DataStore
- ⚡ **Power-up effects** — each changes gameplay meaningfully
- 🚪 **3 hand-crafted levels** — with increasing difficulty and hazards
- 🔊 **Audio & particles** — coins sparkle, portals swirl, death bursts
- 📱 **Published** — playable on Roblox with share link

---

## 🚀 How to Use This

1. Start with Session 1
2. Work through each session in order
3. Each session builds on the previous one
4. Read the code explanations — they teach the *why*, not just the *what*
5. After Session 15, write your REFLECTION.md

---

## 🔗 Prerequisites

- Roblox Studio (free download at roblox.com)
- Basic programming knowledge (variables, loops, functions, if/else)
- No prior Luau/Roblox experience needed — this path teaches you everything
