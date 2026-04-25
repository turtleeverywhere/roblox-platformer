# ⏱️ Session 5: Timer System Deep Dive & Best Times

**Goal:** Polish the timer UI, add countdown before run starts, track and display best times, add pause/restart logic.

**Time:** ~60 min  
**Files created:** `sessions/05-timer.md`  
**Prerequisites:** Sessions 1–4 complete

---

## 🎯 What We're Adding

- ⏰ Countdown "3, 2, 1, GO!" before the run starts
- 🏆 Persistent best-time leaderboard via DataStore
- 🎨 Polished timer HUD with better visuals
- ⏸️ Pause menu (press Escape to pause/resume)
- 🔄 Restart button

---

## ⏲️ Step 1 — Countdown Before Start

When the player steps on the start portal, don't start immediately — give them 3 seconds to get ready.

Update `GameManager` to add a `COUNTDOWN` phase:

```lua
-- In GameManager.lua — add new state
local GameState = {
    WAITING = "waiting",
    COUNTDOWN = "countdown",  -- NEW
    RUNNING = "running",
    FINISHED = "finished",
    DEAD = "dead"
}

-- Replace startRun with countdown
local function startRun(player)
    local state = getState(player)
    if state ~= GameState.WAITING then return end

    setState(player, GameState.COUNTDOWN)

    -- After 3 seconds, actually start
    task.delay(3, function()
        -- Double-check they're still in countdown (didn't die)
        if getState(player) == GameState.COUNTDOWN then
            _G.currentLevelTime = LEVEL_TIME
            setState(player, GameState.RUNNING)
        end
    end)
end
```

Now update `HUDController` to show the countdown:

```lua
-- In stateChangedEvent handler — add countdown display
if state == "countdown" then
    -- Start countdown sequence
    for i = 3, 1, -1 do
        stateLabel.Text = tostring(i)
        stateLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
        stateLabel.TextSize = 80
        -- Pulse animation
        local tween = TweenService:Create(stateLabel, TweenInfo.new(0.3), {
            TextSize = 60
        })
        tween:Play()
        task.wait(1)
    end
    stateLabel.Text = "GO!"
    stateLabel.TextColor3 = Color3.fromRGB(50, 255, 50)
    task.wait(0.5)
    stateLabel.Text = ""
end
```

---

## 🏆 Step 2 — DataStore for Best Times

Create `LeaderboardService` in `ServerScriptService`:

```lua
-- LeaderboardService.lua (ServerScript)
-- Persists best completion times per player

local Players = game:GetService("Players")
local DataStoreService = game:GetService("DataStoreService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local LEADERBOARD_KEY = "PlatformerLeaderboard"
local TOP_N = 10  -- store top 10 best times

local leaderboardStore = DataStoreService:GetDataStore(LEADERBOARD_KEY)

-- Get all stored times
local function getLeaderboard()
    local success, data = pcall(function()
        return leaderboardStore:GetAsync("global") or {}
    end)
    if not success then
        warn("[LeaderboardService] Failed to load: " .. tostring(data))
        return {}
    end
    return data
end

-- Save a new time if it's good enough
local function recordTime(playerName, time)
    local leaderboard = getLeaderboard()

    -- Add new time (lower is better)
    table.insert(leaderboard, {name = playerName, time = time})

    -- Sort by time ascending (fastest first)
    table.sort(leaderboard, function(a, b)
        return a.time < b.time
    end)

    -- Keep only top N
    while #leaderboard > TOP_N do
        table.remove(leaderboard)
    end

    -- Save back
    local success, err = pcall(function()
        leaderboardStore:SetAsync("global", leaderboard)
    end)
    if not success then
        warn("[LeaderboardService] Failed to save: " .. tostring(err))
    end

    return leaderboard
end

-- Remote for clients to request leaderboard
local requestEvent = Instance.new("RemoteFunction")
requestEvent.Name = "RequestLeaderboard"
requestEvent.Parent = ReplicatedStorage

requestEvent.OnServerInvoke = function()
    return getLeaderboard()
end

-- Expose recordTime globally for GameManager to call
_G.recordTime = recordTime

-- Auto-record when player finishes
ReplicatedStorage:WaitForChild("StateChanged").OnServerEvent:Connect(function(player, data)
    if data and data.state == "finished" then
        local timeTaken = LEVEL_TIME - (_G.currentLevelTime or 0)
        local leaderboard = recordTime(player.Name, timeTaken)
        print(string.format("[Leaderboard] %s finished in %.1fs", player.Name, timeTaken))
    end
end)

print("[LeaderboardService] Ready")
```

---

## 📊 Step 3 — Leaderboard UI

Create `LeaderboardUI` in `StarterGui`:

```lua
-- LeaderboardUI.lua (LocalScript)
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- Main leaderboard screen
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "LeaderboardUI"
screenGui.ResetOnSpawn = false
screenGui.Enabled = false  -- hidden by default
screenGui.Parent = playerGui

-- Background
local bg = Instance.new("Frame")
bg.Size = UDim2.new(0, 400, 0, 500)
bg.Position = UDim2.new(0.5, -200, 0.5, -250)
bg.BackgroundColor3 = Color3.fromRGB(20, 20, 30)
bg.BackgroundTransparency = 0.2
bg.BorderSizePixel = 0
bg.Parent = screenGui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 10)
corner.Parent = bg

-- Title
local title = Instance.new("TextLabel")
title.Size = UDim2.new(1, 0, 0, 50)
title.Position = UDim2.new(0, 0, 0, 10)
title.BackgroundTransparency = 1
title.Text = "🏆 BEST TIMES"
title.TextColor3 = Color3.fromRGB(255, 215, 0)
title.TextScaled = true
title.Font = Enum.Font.GothamBold
title.Parent = bg

-- List container (Scrollable)
local scrollFrame = Instance.new("ScrollingFrame")
scrollFrame.Size = UDim2.new(0.9, 0, 0.8, 0)
scrollFrame.Position = UDim2.new(0.05, 0, 0.15, 0)
scrollFrame.BackgroundTransparency = 1
scrollFrame.ScrollBarThickness = 5
scrollFrame.Parent = bg

local listLayout = Instance.new("UIListLayout")
listLayout.Padding = UDim.new(0, 5)
listLayout.Parent = scrollFrame

-- Close button
local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 40, 0, 40)
closeBtn.Position = UDim2.new(1, -50, 0, 5)
closeBtn.BackgroundColor3 = Color3.fromRGB(100, 100, 120)
closeBtn.Text = "X"
closeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
closeBtn.Font = Enum.Font.GothamBold
closeBtn.Parent = bg
closeBtn.MouseButton1Click:Connect(function()
    screenGui.Enabled = false
end)

-- Populate leaderboard from server
local function populateLeaderboard(data)
    -- Clear existing entries
    for _, child in ipairs(scrollFrame:GetChildren()) do
        if child:IsA("TextLabel") then child:Destroy() end
    end

    for i, entry in ipairs(data) do
        local row = Instance.new("TextLabel")
        row.Size = UDim2.new(1, 0, 0, 30)
        row.BackgroundTransparency = 1

        local medal = i == 1 and "🥇" or i == 2 and "🥈" or i == 3 and "🥉" or i .. "."
        row.Text = string.format("%s %-20s %6.1fs", medal, entry.name, entry.time)
        row.TextColor3 = i <= 3 and Color3.fromRGB(255, 215, 0) or Color3.fromRGB(200, 200, 210)
        row.TextXAlignment = Enum.TextXAlignment.Left
        row.Font = Enum.Font.Gotham
        row.Parent = scrollFrame
    end

    if #data == 0 then
        local empty = Instance.new("TextLabel")
        empty.Size = UDim2.new(1, 0, 0, 40)
        empty.BackgroundTransparency = 1
        empty.Text = "No times yet!\nBe the first!"
        empty.TextColor3 = Color3.fromRGB(150, 150, 160)
        empty.TextScaled = true
        empty.Parent = scrollFrame
    end
end

-- Listen for leaderboard request
local requestEvent = ReplicatedStorage:WaitForChild("RequestLeaderboard")
requestEvent:InvokeServer()  -- ask server for data
```

Actually, we need a cleaner approach. Create a button that opens the leaderboard and populates it:

```lua
-- In HUDController — add leaderboard button and functionality

-- Leaderboard button (in HUD)
local lbBtn = Instance.new("TextButton")
lbBtn.Name = "LeaderboardBtn"
lbBtn.Size = UDim2.new(0, 50, 0, 50)
lbBtn.Position = UDim2.new(1, -70, 0, 20)
lbBtn.BackgroundColor3 = Color3.fromRGB(50, 50, 80)
lbBtn.Text = "🏆"
lbBtn.TextScaled = true
lbBtn.Font = Enum.Font.GothamBold
lbBtn.Parent = screenGui

local lbUi = playerGui:WaitForChild("LeaderboardUI")
lbBtn.MouseButton1Click:Connect(function()
    lbUi.Enabled = true
    local data = requestEvent:InvokeServer()
    populateLeaderboard(data)
end)
```

---

## ⏸️ Step 4 — Pause Menu

Press Escape to pause:

```lua
-- PauseController.lua (LocalScript in StarterGui)
local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

-- Pause state
local isPaused = false

-- Pause overlay
local pauseOverlay = Instance.new("ScreenGui")
pauseOverlay.Name = "PauseOverlay"
pauseOverlay.Enabled = false
pauseOverlay.Parent = playerGui

local pauseBg = Instance.new("Frame")
pauseBg.Size = UDim2.new(1, 0, 1, 0)
pauseBg.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
pauseBg.BackgroundTransparency = 0.5
pauseBg.BorderSizePixel = 0
pauseBg.Parent = pauseOverlay

local pauseLabel = Instance.new("TextLabel")
pauseLabel.Size = UDim2.new(0, 300, 0, 60)
pauseLabel.Position = UDim2.new(0.5, -150, 0.35, 0)
pauseLabel.BackgroundTransparency = 1
pauseLabel.Text = "⏸️ PAUSED"
pauseLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
pauseLabel.TextScaled = true
pauseLabel.Font = Enum.Font.GothamBold
pauseLabel.Parent = pauseBg

local resumeBtn = Instance.new("TextButton")
resumeBtn.Size = UDim2.new(0, 200, 0, 50)
resumeBtn.Position = UDim2.new(0.5, -100, 0.5, 0)
resumeBtn.BackgroundColor3 = Color3.fromRGB(50, 150, 50)
resumeBtn.Text = "RESUME"
resumeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
resumeBtn.TextScaled = true
resumeBtn.Font = Enum.Font.GothamBold
resumeBtn.Parent = pauseBg

local restartBtn = Instance.new("TextButton")
restartBtn.Size = UDim2.new(0, 200, 0, 50)
restartBtn.Position = UDim2.new(0.5, -100, 0.5, 60)
restartBtn.BackgroundColor3 = Color3.fromRGB(180, 60, 60)
restartBtn.Text = "RESTART"
restartBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
restartBtn.TextScaled = true
restartBtn.Font = Enum.Font.GothamBold
restartBtn.Parent = pauseBg

-- Toggle pause
local function togglePause()
    isPaused = not isPaused
    pauseOverlay.Enabled = isPaused

    if isPaused then
        -- Pause game
        ReplicatedStorage:PauseGame:FireServer()  -- future
    else
        -- Resume game
        ReplicatedStorage:ResumeGame:FireServer()  -- future
    end
end

-- Escape key listener
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    if input.KeyCode == Enum.KeyCode.Escape then
        togglePause()
    end
end)

resumeBtn.MouseButton1Click:Connect(togglePause)
restartBtn.MouseButton1Click:Connect(function()
    -- Restart: fire server, close pause menu
    ReplicatedStorage:RestartRun:FireServer()
    pauseOverlay.Enabled = false
    isPaused = false
end)
```

---

## ✅ Session 5 Checklist

- [ ] Start portal triggers 3-2-1-GO countdown before run starts
- [ ] Countdown displayed in HUD with pulse animation
- [ ] `LeaderboardService` DataStore saves top 10 best times
- [ ] Best time recorded automatically on finish
- [ ] Leaderboard UI opens via 🏆 button in HUD
- [ ] Leaderboard shows top 10 with medals (🥇🥈🥉) for top 3
- [ ] Pause menu opens on Escape key
- [ ] Resume and Restart buttons work in pause menu
- [ ] Timer turns red when ≤10 seconds

---

## 🧠 Key Concepts Learned

| Concept | What It Does |
|---------|--------------|
| **DataStore** | Persistent key-value storage across sessions |
| **pcall** | Protected call — catches DataStore errors without crashing |
| **InvokeServer** | RemoteFunction call (client → server, waits for response) |
| **InvokeClient** | RemoteFunction call (server → client) |
| **Pause via overlay** | Disabling/enabling ScreenGuis freezes UI without pausing logic |
| **table.sort** | Sort leaderboard times (ascending = fastest first) |

---

## 🔗 Session 6 Preview

Next session: **Collectible Coins**  
You'll create coin parts scattered around the level, a coin collection system with sound + particle effects, and a coin counter in the HUD.
