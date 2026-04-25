# 🎨 Session 12: UI Polish & Final HUD

**Goal:** Consolidate all HUD elements, build proper death/win screens with stats, add smooth state transitions, and polish every visual detail.

**Time:** ~60 min  
**Files created:** `sessions/12-ui-polish.md`  
**Prerequisites:** Sessions 1–11 complete

---

## 🎯 What "Polished" Means

- Every state has a clear visual representation
- Transitions between states feel smooth (not jarring)
- All information is visible without being cluttered
- Visual feedback is immediate (< 100ms)

---

## 🖥️ Step 1 — Unified HUD Controller

Combine all HUD elements into one clean controller. This supersedes the earlier HUDController:

```lua
-- HUDController.lua (LocalScript in StarterGui)
-- Unified, polished HUD

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- Remove any old HUDs
local oldHud = playerGui:FindFirstChild("GameHUD")
if oldHud then oldHud:Destroy() end

-- Main screen
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "GameHUD"
screenGui.ResetOnSpawn = false
screenGui.Parent = playerGui

-- ═══════════════════════════════════════
-- TOP BAR: Timer + Coins + Shop Button
-- ═══════════════════════════════════════
local topBar = Instance.new("Frame")
topBar.Name = "TopBar"
topBar.Size = UDim2.new(1, 0, 0, 60)
topBar.Position = UDim2.new(0, 0, 0, 0)
topBar.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
topBar.BackgroundTransparency = 0.4
topBar.BorderSizePixel = 0
topBar.Parent = screenGui

-- Timer
local timerLabel = Instance.new("TextLabel")
timerLabel.Name = "Timer"
timerLabel.Size = UDim2.new(0, 120, 0, 50)
timerLabel.Position = UDim2.new(0.5, -60, 0, 5)
timerLabel.BackgroundTransparency = 1
timerLabel.Text = "60"
timerLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
timerLabel.TextScaled = true
timerLabel.Font = Enum.Font.GothamBold
timerLabel.Parent = topBar

-- Coin counter
local coinLabel = Instance.new("TextLabel")
coinLabel.Name = "Coins"
coinLabel.Size = UDim2.new(0, 100, 0, 40)
coinLabel.Position = UDim2.new(1, -110, 0, 10)
coinLabel.BackgroundTransparency = 1
coinLabel.Text = "🪙 0"
coinLabel.TextColor3 = Color3.fromRGB(255, 215, 0)
coinLabel.TextScaled = true
coinLabel.Font = Enum.Font.GothamBold
coinLabel.TextXAlignment = Enum.TextXAlignment.Right
coinLabel.Parent = topBar

-- Shop button
local shopBtn = Instance.new("TextButton")
shopBtn.Name = "ShopBtn"
shopBtn.Size = UDim2.new(0, 50, 0, 40)
shopBtn.Position = UDim2.new(1, -170, 0, 10)
shopBtn.BackgroundColor3 = Color3.fromRGB(80, 50, 120)
shopBtn.Text = "🛒"
shopBtn.TextScaled = true
shopBtn.Font = Enum.Font.GothamBold
shopBtn.Parent = topBar
shopBtn.MouseButton1Click:Connect(function()
    -- Toggle shop
    local shop = playerGui:FindFirstChild("ShopUI")
    if shop then shop.Enabled = not shop.Enabled end
end)

-- Leaderboard button
local lbBtn = Instance.new("TextButton")
lbBtn.Name = "LeaderboardBtn"
lbBtn.Size = UDim2.new(0, 50, 0, 40)
lbBtn.Position = UDim2.new(1, -230, 0, 10)
lbBtn.BackgroundColor3 = Color3.fromRGB(50, 80, 100)
lbBtn.Text = "🏆"
lbBtn.TextScaled = true
lbBtn.Font = Enum.Font.GothamBold
lbBtn.Parent = topBar
lbBtn.MouseButton1Click:Connect(function()
    local lb = playerGui:FindFirstChild("LeaderboardUI")
    if lb then lb.Enabled = not lb.Enabled end
end)

-- ═══════════════════════════════════════
-- STATE OVERLAY (center screen)
-- ═══════════════════════════════════════
local stateOverlay = Instance.new("Frame")
stateOverlay.Name = "StateOverlay"
stateOverlay.Size = UDim2.new(1, 0, 1, 0)
stateOverlay.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
stateOverlay.BackgroundTransparency = 1
stateOverlay.BorderSizePixel = 0
stateOverlay.ZIndex = 10
stateOverlay.Parent = screenGui

local stateLabel = Instance.new("TextLabel")
stateLabel.Name = "StateLabel"
stateLabel.Size = UDim2.new(0, 500, 0, 100)
stateLabel.Position = UDim2.new(0.5, -250, 0.4, -50)
stateLabel.BackgroundTransparency = 1
stateLabel.Text = ""
stateLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
stateLabel.TextScaled = true
stateLabel.Font = Enum.Font.GothamBold
stateLabel.Parent = stateOverlay

-- ═══════════════════════════════════════
-- TIMER TICK
-- ═══════════════════════════════════════
local timerTickEvent = ReplicatedStorage:WaitForChild("TimerTick")
timerTickEvent.OnClientEvent:Connect(function(timeRemaining)
    timerLabel.Text = tostring(math.max(0, timeRemaining))

    if timeRemaining <= 10 then
        timerLabel.TextColor3 = Color3.fromRGB(255, 50, 50)
        -- Pulse animation
        local tween = TweenService:Create(timerLabel, TweenInfo.new(0.2), {
            TextSize = 44
        })
        tween:Play()
        tween.Completed:Connect(function()
            timerLabel.TextSize = 40
        end)
    else
        timerLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    end
end)

-- ═══════════════════════════════════════
-- STATE CHANGES
-- ═══════════════════════════════════════
local stateChangedEvent = ReplicatedStorage:WaitForChild("StateChanged")
stateChangedEvent.OnClientEvent:Connect(function(data)
    local state = data.state

    if state == "waiting" then
        fadeOutOverlay()
        stateLabel.Text = ""

    elseif state == "countdown" then
        runCountdown()

    elseif state == "running" then
        fadeOutOverlay()

    elseif state == "finished" then
        showWinScreen()

    elseif state == "dead" then
        showDeathScreen()
    end
end)

-- ═══════════════════════════════════════
-- COIN UPDATES
-- ═══════════════════════════════════════
local coinCollectedEvent = ReplicatedStorage:WaitForChild("CoinCollected")
coinCollectedEvent.OnClientEvent:Connect(function(data)
    coinLabel.Text = "🪙 " .. data.newTotal

    -- Pop animation on coin gain
    local tween = TweenService:Create(coinLabel, TweenInfo.new(0.15), {
        TextSize = 22
    })
    tween:Play()
    tween.Completed:Connect(function()
        local tween2 = TweenService:Create(coinLabel, TweenInfo.new(0.15), {
            TextSize = 20
        })
        tween2:Play()
    end)
end)

-- ═══════════════════════════════════════
-- HELPER FUNCTIONS
-- ═══════════════════════════════════════
function runCountdown()
    stateOverlay.BackgroundTransparency = 0.7
    stateOverlay.BackgroundColor3 = Color3.fromRGB(0, 0, 0)

    for i = 3, 1, -1 do
        stateLabel.Text = tostring(i)
        stateLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
        stateLabel.TextSize = 80

        local scaleTween = TweenService:Create(stateLabel, TweenInfo.new(0.3), {
            TextSize = 60
        })
        scaleTween:Play()
        task.wait(1)
    end

    stateLabel.Text = "GO!"
    stateLabel.TextColor3 = Color3.fromRGB(50, 255, 50)
    task.wait(0.5)
    fadeOutOverlay()
end

function showWinScreen()
    stateOverlay.BackgroundTransparency = 0.6
    stateOverlay.BackgroundColor3 = Color3.fromRGB(0, 40, 0)
    stateLabel.Text = "🎉 LEVEL COMPLETE!"
    stateLabel.TextColor3 = Color3.fromRGB(50, 255, 50)
    stateLabel.TextSize = 60

    task.delay(3, fadeOutOverlay)
end

function showDeathScreen()
    stateOverlay.BackgroundTransparency = 0.6
    stateOverlay.BackgroundColor3 = Color3.fromRGB(60, 0, 0)
    stateLabel.Text = "💀 WASTED"
    stateLabel.TextColor3 = Color3.fromRGB(255, 80, 80)
    stateLabel.TextSize = 60

    task.delay(2, fadeOutOverlay)
end

function fadeOutOverlay()
    local tween = TweenService:Create(stateOverlay, TweenInfo.new(0.5), {
        BackgroundTransparency = 1
    })
    tween:Play()
end

print("[HUDController] Unified HUD ready")
```

---

## 🎨 Step 2 — Smooth Number Transitions

When the coin count changes, animate the number rolling up:

```lua
-- Animated coin counter
local function animateNumber(label, from, to, duration)
    local steps = 20
    local delta = (to - from) / steps
    local current = from

    for i = 1, steps do
        current = current + delta
        label.Text = "🪙 " .. math.floor(current + 0.5)
        task.wait(duration / steps)
    end
    label.Text = "🪙 " .. to
end

-- Usage:
task.spawn(animateNumber, coinLabel, oldTotal, newTotal, 0.3)
```

---

## ✅ Session 12 Checklist

- [ ] Unified HUD shows timer, coins, shop button, leaderboard button simultaneously
- [ ] Timer turns red and pulses when ≤10 seconds
- [ ] Countdown "3, 2, 1, GO!" with scale animation
- [ ] Death screen: dark red overlay, "💀 WASTED" text, fades after 2s
- [ ] Win screen: dark green overlay, "🎉 LEVEL COMPLETE!" text, fades after 3s
- [ ] Coin counter animates when coins change
- [ ] All state transitions are smooth (no jarring instant changes)
- [ ] Shop button toggles shop UI
- [ ] Leaderboard button toggles leaderboard UI

---

## 🧠 Key Concepts Learned

| Concept | What It Does |
|---------|--------------|
| **ZIndex** | Layer ordering — higher = in front |
| **TweenService text animation** | Animate TextSize for pulse effect |
| **task.spawn + animate** | Concurrent number rolling animation |
| **BackgroundTransparency tween** | Smooth fade in/out for overlays |
| **UIGridLayout** | Clean grid arrangement of UI elements |

---

## 🔗 Session 13 Preview

Next session: **Testing, Bug Finding & Fixing**  
Play through every level, find bugs, fix edge cases (falling during countdown, buying while dead, etc.), and stress-test the DataStore calls.
