# 🚀 Session 14: Publishing & Community

**Goal:** Prepare your game for Roblox publishing — thumbnail, description, game settings, permissions, and sharing strategies.

**Time:** ~60 min  
**Files created:** `sessions/14-publishing.md`  
**Prerequisites:** Sessions 1–13 complete

---

## 🎯 Before You Publish

Roblox games live or die by:
1. **First impression** — thumbnail + title
2. **Description** — what does it say in 2 sentences?
3. **Retention** — do players come back?
4. **Sharing** — how do people find it?

---

## 🖼️ Step 1 — Create a Thumbnail

In Roblox Studio:
1. **File → Game Settings → Thumbnails**
2. Take a screenshot in Studio (press `Print` key or View → Screenshot)
3. Upload as **Main Thumbnails** (1 at 512×512 minimum)
4. Upload 3 more as **Game Page Thumbnails** showing different angles

**What makes a good thumbnail:**
- Show the finish portal with the player running toward it
- Bright, clear platformer aesthetic
- Time pressure visible (timer in frame)
- Colorful coins scattered around

If you can't screenshot well, use a render service or ask a friend.

---

## 📝 Step 2 — Write a Description

**Template:**
```
[Game Name] — A precision platformer with a twist.

⏱️ Race against the clock through 3 challenging levels.
🪙 Collect coins, unlock power-ups, and dominate the leaderboard.
🏆 Can you top the charts?

Controls: WASD to move, SPACE to jump, B for shop, ESC to pause.
```

**Tips:**
- Lead with what's unique (timer + coins + shop combo)
- Don't just say "fun" — show what makes it fun
- Include controls (helps new players)
- Keep it under 200 characters for the preview

---

## ⚙️ Step 3 — Game Settings

**File → Game Settings:**

| Setting | Value | Why |
|---------|-------|-----|
| **Name** | `[YourName]s Platformer` | Personal branding |
| **Description** | (from Step 2) | |
| **Genre** | `Adventure` or `Platformer` | Helps category discovery |
| **Playable devices** | PC + Mobile (check both) | Mobile = touch controls |
| **Maximum players** | `4` (or more if you want multiplayer) | Start small |
| **Allow custom chat** | `Off` (no chat needed for platformer) | Simpler |
| **Violence level** | `Mild` (no blood/gore needed) | Safe for all ages |
| **Age recommendation** | `All Ages` | Maximum audience |

---

## 📱 Step 4 — Mobile/Touch Controls

If you want mobile players (and you should — Roblox has huge mobile audience):

Add a **TouchController** LocalScript:

```lua
-- TouchController.lua (LocalScript in StarterGui)
-- Virtual joystick + jump button for mobile

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local playerGui = game.Players.LocalPlayer:WaitForChild("PlayerGui")

-- Only show on touch devices
if not UserInputService.TouchEnabled then return end

local screenGui = Instance.new("ScreenGui")
screenGui.Name = "TouchControls"
screenGui.Parent = playerGui

-- Left side: virtual joystick
local joystickFrame = Instance.new("Frame")
joystickFrame.Name = "Joystick"
joystickFrame.Size = UDim2.new(0, 150, 0, 150)
joystickFrame.Position = UDim2.new(0, 20, 1, -170)
joystickFrame.BackgroundColor3 = Color3.fromRGB(100, 100, 120)
joystickFrame.BackgroundTransparency = 0.5
joystickFrame.BorderSizePixel = 0
joystickFrame.Parent = screenGui

local joystickInner = Instance.new("Frame")
joystickInner.Name = "Knob"
joystickInner.Size = UDim2.new(0, 60, 0, 60)
joystickInner.Position = UDim2.new(0.5, -30, 0.5, -30)
joystickInner.BackgroundColor3 = Color3.fromRGB(180, 180, 200)
joystickInner.BorderSizePixel = 0
joystickInner.Parent = joystickFrame

local joystickCorner = Instance.new("UICorner")
joystickCorner.CornerRadius = UDim.new(0, 30)
joystickCorner.Parent = joystickInner

-- Right side: jump button
local jumpBtn = Instance.new("TextButton")
jumpBtn.Name = "JumpBtn"
jumpBtn.Size = UDim2.new(0, 100, 0, 100)
jumpBtn.Position = UDim2.new(1, -120, 1, -120)
jumpBtn.BackgroundColor3 = Color3.fromRGB(80, 100, 80)
jumpBtn.BackgroundTransparency = 0.3
jumpBtn.Text = "JUMP"
jumpBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
jumpBtn.TextScaled = true
jumpBtn.Font = Enum.Font.GothamBold
jumpBtn.BorderSizePixel = 0
jumpBtn.Parent = screenGui

local jumpCorner = Instance.new("UICorner")
jumpCorner.CornerRadius = UDim.new(0, 50)
jumpCorner.Parent = jumpBtn

-- Joystick drag logic
local dragging = false
local inputService = UserInputService

joystickFrame.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch then
        dragging = true
    end
end)

joystickFrame.InputEnded:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch then
        dragging = false
        joystickInner.Position = UDim2.new(0.5, -30, 0.5, -30)
    end
end)

inputService.TouchMoved:Connect(function(input, gameProcessed)
    if not dragging then return end
    -- Move knob based on touch delta
end)

jumpBtn.InputBegan:Connect(function(input)
    if input.UserInputType == Enum.UserInputType.Touch then
        -- Fire jump
        ReplicatedStorage:WaitForChild("JumpInput"):FireServer()
    end
end)
```

> **Note:** Full virtual joystick implementation is complex — for now, focus on publishing without mobile controls first and add touch later.

---

## 👥 Step 5 — Permissions & Multiplayer

If you want others to play with you:
1. **Home → Edit → Game Settings → Permissions**
2. **Who can play:** `Everyone` (public) or `Friends` (private with friends)
3. **Who can invite:** `Everyone` or `Friends`
4. **Copy game link** to share

For now, start with **Friends Only** while you're actively testing:

```
Game Link: https://www.roblox.com/games/XXXXXXXXX/
```

---

## 📊 Step 6 — Analytics Setup

In Roblox Creator Dashboard (web):
1. **Analytics → Overview** — track DAU (daily active users), retention
2. **Retention** — are players coming back after day 1?
3. **Funnel** — where do players drop off in your game?

Set up **Custom Events** for key metrics:
- `level_completed` (level 1/2/3)
- `powerup_purchased` (which power-up)
- `coin_collected` (total coins per session)
- `death_reason` (pit/spike/timeout)

---

## ✅ Session 14 Checklist

- [ ] Thumbnail created and uploaded
- [ ] Game description written (under 200 chars)
- [ ] Game settings configured (genre, devices, players, age rating)
- [ ] Published to Roblox (private for now)
- [ ] Share link works and loads the game
- [ ] No crash on initial load (test on incognito account)
- [ ] Mobile touch controls considered (optional — can add later)
- [ ] Analytics events planned for tracking

---

## 🧠 Key Concepts Learned

| Concept | What It Does |
|---------|--------------|
| **Thumbnail** | #1 factor in whether players click your game |
| **Game Settings** | Configures discoverability, audience, and permissions |
| **Touch controls** | Virtual joystick + jump button for mobile |
| **Custom analytics** | Track exactly what players do in your game |
| **Friends-only testing** | Test with real users without public exposure |

---

## 🔗 Session 15 Preview

Next session: **Iterate & Grow**  
Based on analytics and feedback, iterate on difficulty, add new levels, and plan features for future updates.
