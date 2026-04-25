# 🎓 Roblox Platformer — Reflection

*Written after completing the 15-session learning path. Capture what you learned before it fades.*

---

## 🧠 What I Learned

### Luau / Roblox Specific

- **State machines** — The WAITING → COUNTDOWN → RUNNING → FINISHED/DEAD pattern is clean and prevents invalid states
- **Server-authoritative design** — Timer runs server-side; clients can't cheat it. Same for coins and purchases
- **RemoteEvent vs RemoteFunction** — Fire-and-forget vs request/response. Use the right one.
- **DataStore quirks** — It can fail under load. Always pcall + retry. Data can be lost on crash without incremental saves
- **TweenService** — Animations that would take hundreds of lines of math become 5 lines of TweenInfo
- **ParticleEmitter** — GPU-driven particles for effects. The key params: ColorSequence, Size, Lifetime, Speed, Rate
- **ModuleScript** — `require()` for shared data (catalogs, configs). Clean separation of data and logic

### Game Design

- **Timer + coins + shop = good core loop** — Clear goal, reward loop, progression system
- **Checkpoints make or break difficulty** — Without them, hard levels feel unfair. With them, they're challenging but fair
- **Visual feedback is half the game** — The same mechanics feel boring without particles, sounds, and color changes
- **Testing with real users reveals everything** — Logic can't find the bugs that frustrate human players
- **"Feel" is tunable numbers** — AIR_CONTROL, JUMP_FORCE, GRAVITY — the difference between a good platformer and a great one is tweaking these values

### What I'd Do Differently

1. **Start smaller** — 1 level + timer + coins is a complete game. Adding shop and 3 levels from day 1 meant a lot of scope. A tighter MVP would have tested better.
2. **Mobile controls from day 1** — Roblox has a huge mobile audience. Adding touch later is harder than building it in.
3. **Analytics events before publishing** — I didn't track what players actually did. Can't improve what you don't measure.
4. **Write tests for edge cases** — The "double-collection" bug and "timer continues after death" were preventable with unit tests.

---

## 🎯 The "One Thing" That Makes This Unique

*What would you tell someone to convince them to play your game instead of the thousands of other platformers?*

> **Answer (fill in after thinking):** _____________________________________________

---

## 📊 Metrics (After 1 Week Live)

| Metric | Value |
|--------|-------|
| Total plays | |
| Unique players | |
| DAU average | |
| Day 1 retention | |
| Day 7 retention | |
| Most played level | |
| Most purchased power-up | |
| Average completion rate (Level 1) | |

---

## 🚀 Roadmap — Next 3 Features

### Feature 1: ____________________
**Why:** _____________________________________________  
**Effort:** Low / Medium / High  
**Target:** Week 2 / Week 3 / Week 4

### Feature 2: ____________________
**Why:** _____________________________________________  
**Effort:** Low / Medium / High  
**Target:** Week 2 / Week 3 / Week 4

### Feature 3: ____________________
**Why:** _____________________________________________  
**Effort:** Low / Medium / High  
**Target:** Week 2 / Week 3 / Week 4

---

## 💡 Biggest Surprise

*What surprised you most about the development process?* _____________________________________________

---

## 📝 Notes to Self

*Things you want to remember for your next game:*
- _____________________________________________
- _____________________________________________
- _____________________________________________
