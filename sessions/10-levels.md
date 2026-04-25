# 🗺️ Session 10: Level Design & Progression

**Goal:** Design 3 distinct levels with increasing difficulty, build a level selector, and implement progression unlocks.

**Time:** ~90 min  
**Files created:** `sessions/10-levels.md`  
**Prerequisites:** Sessions 1–9 complete

---

## 🎯 Level Progression Philosophy

**Level 1:** Teach the basics — timing, jumping, coins  
**Level 2:** Introduce hazards + checkpoints — now it's real  
**Level 3:** Master level — all mechanics combined, tight time limit

---

## 🏗️ Step 1 — Level Architecture

Organize levels using **Model** containers in Workspace:

```
Workspace/
├── Levels/
│   ├── Level1/       ← Container model
│   │   ├── Platforms
│   │   ├── Checkpoints
│   │   ├── Coins
│   │   ├── Hazards
│   │   └── FinishArea
│   ├── Level2/
│   └── Level3/
└── LevelManager      ← Script controlling which level is active
```

Each level is a **Model** (folder-like container). All parts inside are cloned when the level loads.

---

## 📐 Level 1 — "The Warm-Up" (Easy)

**Theme:** Bright, grassy, friendly  
**Time limit:** 60 seconds  
**Length:** 60 studs

**Platform layout:**
| Platform | Position | Size | Notes |
|----------|----------|------|-------|
| Start | (0, 0.5, 0) | 16×1×16 | Green grass |
| P1 | (0, 2, 15) | 8×1×6 | straight across |
| P2 | (5, 3, 22) | 6×1×6 | slight elevation |
| P3 | (0, 4, 30) | 6×1×6 | |
| P4 | (-5, 4.5, 38) | 6×1×6 | |
| P5 | (0, 5, 46) | 6×1×6 | |
| Finish | (0, 0.5, 60) | 16×1×16 | Orange |

**Checkpoints:** 2 (at Platform3, Platform5)  
**Coins:** 12 (spread generously, no risk)  
**Hazards:** None

---

## 📐 Level 2 — "Hazard Highway" (Medium)

**Theme:** Industrial, dark, metallic  
**Time limit:** 75 seconds  
**Length:** 80 studs

**New mechanics:**
- Moving platform (slow, 4s cycle)
- Crusher above platform 3
- Spikes on ground between some platforms
- 3 checkpoints

**Platform layout:**
| Platform | Position | Size | Special |
|----------|----------|------|---------|
| Start | (0, 0.5, 0) | 16×1×16 | |
| P1 | (0, 2, 15) | 6×1×6 | |
| P2 | (6, 3, 24) | 6×1×6 | |
| P3 | (0, 4, 35) | 8×1×6 | Crusher above |
| P4 | (-6, 4.5, 45) | 6×1×6 | Moving (Z axis) |
| P5 | (0, 5, 55) | 6×1×6 | |
| P6 | (6, 5.5, 65) | 6×1×6 | |
| Finish | (0, 0.5, 80) | 16×1×16 | |

**Checkpoints:** 3 (at P2, P4, P6)  
**Coins:** 18  
**Hazards:** 1 Crusher, spike sections between P1-P2, P3-P4

---

## 📐 Level 3 — "The Gauntlet" (Hard)

**Theme:** Volcanic, dark red, lava  
**Time limit:** 90 seconds  
**Length:** 100 studs

**New mechanics:**
- Timed doors (close if you're too slow)
- Conveyor belts (moving platforms)
- Minimal checkpoints (only 2)
- Coins in risky spots

**Platform layout:**
| Platform | Position | Size | Special |
|----------|----------|------|---------|
| Start | (0, 0.5, 0) | 16×1×16 | |
| P1 | (0, 2, 15) | 6×1×6 | Conveyor belt |
| P2 | (8, 3, 25) | 6×1×6 | Moving platform |
| P3 | (0, 4, 38) | 6×1×6 | Timed gate |
| P4 | (-8, 4.5, 48) | 6×1×6 | |
| P5 | (0, 5, 60) | 6×1×6 | Crusher gauntlet |
| P6 | (8, 5.5, 72) | 6×1×6 | Spikes close |
| P7 | (-8, 6, 82) | 6×1×6 | |
| Finish | (0, 0.5, 100) | 16×1×16 | |

**Checkpoints:** 2 (at P3, P6)  
**Coins:** 22 (many in risky spots near spikes)  
**Hazards:** Crushers, spikes, timed gates

---

## 🚪 Step 2 — Level Selector UI

Create a level selection screen:

```lua
-- LevelSelectUI.lua (LocalScript)
local Levels = {
    { id = "level1", name = "🌿 The Warm-Up",    difficulty = "Easy",   unlocked = true,  bestTime = nil },
    { id = "level2", name = "⚙️ Hazard Highway", difficulty = "Medium", unlocked = false, bestTime = nil },
    { id = "level3", name = "🔥 The Gauntlet",  difficulty = "Hard",   unlocked = false, bestTime = nil },
}

local function createLevelCard(levelData)
    local card = Instance.new("Frame")
    card.BackgroundColor3 = levelData.unlocked and Color3.fromRGB(40, 60, 80) or Color3.fromRGB(50, 50, 60)
    card.Size = UDim2.new(1, 0, 0, 80)
    card.BorderSizePixel = 0
    card.Parent = scrollFrame

    local lockIcon = levelData.unlocked and "✓" or "🔒"

    local nameLabel = Instance.new("TextLabel")
    nameLabel.Text = levelData.name
    nameLabel.TextColor3 = levelData.unlocked and Color3.fromRGB(255,255,255) or Color3.fromRGB(100,100,120)
    nameLabel.Parent = card

    local diffLabel = Instance.new("TextLabel")
    diffLabel.Text = levelData.difficulty .. " " .. lockIcon
    diffLabel.TextColor3 = levelData.difficulty == "Easy" and Color3.fromRGB(100,255,100)
                           or levelData.difficulty == "Medium" and Color3.fromRGB(255,200,100)
                           or Color3.fromRGB(255,100,100)
    diffLabel.Parent = card

    if levelData.bestTime then
        local bestLabel = Instance.new("TextLabel")
        bestLabel.Text = string.format("Best: %.1fs", levelData.bestTime)
        bestLabel.TextColor3 = Color3.fromRGB(255,215,0)
        bestLabel.Parent = card
    end

    if levelData.unlocked then
        card.MouseButton1Click:Connect(function()
            selectLevel(levelData.id)
        end)
    end
end
```

---

## ✅ Session 10 Checklist

- [ ] Level1 built with 5 platforms, 2 checkpoints, 12 coins, no hazards
- [ ] Level2 built with moving platform, crusher, spikes, 3 checkpoints, 18 coins
- [ ] Level3 built with conveyors, timed gates, crusher gauntlet, 2 checkpoints, 22 coins
- [ ] Level selector UI shows all 3 levels
- [ ] Levels locked/unlocked state displayed correctly
- [ ] Finishing Level1 unlocks Level2 (and so on)

---

## 🧠 Key Concepts Learned

| Concept | What It Does |
|---------|--------------|
| **Model containers** | Group level parts — clone one model to load a level |
| **Level state** | `{ unlocked, bestTime }` per level tracked in DataStore |
| **Conveyor belt** | Platform moving on a track via TweenService |
| **Timed gate** | Toggled platform that disappears/appears on a schedule |
| **Progression unlock** | Finishing a level sets `unlocked = true` for the next |

---

## 🔗 Session 11 Preview

Next session: **Audio & Particles**  
Add sound effects (jump, land, coin, death, win), particle systems for portals and coins, and ambient background audio.
