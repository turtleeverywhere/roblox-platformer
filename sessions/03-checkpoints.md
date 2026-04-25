# 🚪 Session 3: Checkpoints, Portals & Game States

**Goal:** Build the game state machine, implement checkpoint system, wire up start/finish portals.

**Time:** ~60–90 min  
**Files created:** `sessions/03-checkpoints.md`  
**Prerequisites:** Sessions 1 + 2 complete

---

## 🎯 What You're Building

```
Game States:
  WAITING → (step on start portal) → RUNNING → (reach finish) → FINISHED
                                          ↓ (timer expires / fall)
                                           DEAD → (respawn) → WAITING
```

A proper state machine is the backbone of any game. Everything — timer, coins, UI — reacts to these states.

---

## 📐 Step 1 — Game State Service (Server Script)

Create a **Script** in `ServerScriptService` called `GameManager`:

```lua
-- GameManager.lua (ServerScript)
-- Central state machine — all other scripts read this

local ReplicatedStorage = game:GetService("ReplicatedStorage")
local Players = game:GetService("Players")

-- Game states
local GameState = {
    WAITING = "waiting",
    RUNNING = "running",
    FINISHED = "finished",
    DEAD = "dead"
}

-- Persistent state (per-player)
local playerStates = {}
local playerCheckpoints = {}  -- track furthest checkpoint reached

-- ⏱️ Timer config
local LEVEL_TIME = 60  -- seconds to complete the level

-- Create a RemoteEvent so the server can tell clients when state changes
local stateChangedEvent = Instance.new("RemoteEvent")
stateChangedEvent.Name = "StateChanged"
stateChangedEvent.Parent = ReplicatedStorage

-- Create a RemoteFunction for clients to query current state
local stateQueryFunction = Instance.new("RemoteFunction")
stateQueryFunction.Name = "QueryGameState"
stateQueryFunction.Parent = ReplicatedStorage

-- Expose globally so other scripts can read it
_G.GameState = GameState
_G.currentLevelTime = LEVEL_TIME

-- ─────────────────────────────────────────────
-- State transitions
-- ─────────────────────────────────────────────
local function setState(player, newState)
    playerStates[player] = newState
    stateChangedEvent:FireClient(player, {
        state = newState,
        timeRemaining = _G.currentLevelTime
    })
    print("[GameManager] " .. player.Name .. " → " .. newState)
end

function getState(player)
    return playerStates[player] or GameState.WAITING
end

-- Start the run — triggered by start portal
local function startRun(player)
    local state = getState(player)
    if state ~= GameState.WAITING then return end

    _G.currentLevelTime = LEVEL_TIME  -- reset timer
    setState(player, GameState.RUNNING)
end

-- Finish the run — triggered by finish portal
local function finishRun(player)
    local state = getState(player)
    if state ~= GameState.RUNNING then return end

    setState(player, GameState.FINISHED)
end

-- Kill the player — triggered by timer or death zone
local function killPlayer(player)
    local state = getState(player)
    if state ~= GameState.RUNNING then return end

    setState(player, GameState.DEAD)

    -- Respawn after short delay
    task.delay(1.5, function()
        local character = player.Character
        if character then
            character:FindFirstChild("Humanoid").Health = 0
        end
        player:LoadCharacter()
        setState(player, GameState.WAITING)
    end)
end

-- Save checkpoint
local function saveCheckpoint(player, checkpointId)
    local current = playerCheckpoints[player] or 0
    if checkpointId > current then
        playerCheckpoints[player] = checkpointId
        print("[GameManager] " .. player.Name .. " reached checkpoint " .. checkpointId)
    end
end

-- Respawn at checkpoint
local function respawnAtCheckpoint(player)
    -- TODO: wire up to actual checkpoint positions (Session 3)
    player:LoadCharacter()
    setState(player, GameState.WAITING)
end

-- ─────────────────────────────────────────────
-- Remote callbacks
-- ─────────────────────────────────────────────
stateQueryFunction.OnServerInvoke = function(player)
    return {
        state = getState(player),
        timeRemaining = _G.currentLevelTime
    }
end

ReplicatedStorage:WaitForChild("StartRun"):Connect(startRun)
ReplicatedStorage:WaitForChild("FinishRun"):Connect(finishRun)
ReplicatedStorage:WaitForChild("KillPlayer"):Connect(killPlayer)
ReplicatedStorage:WaitForChild("SaveCheckpoint"):Connect(saveCheckpoint)

-- ─────────────────────────────────────────────
-- Per-player state initialization
-- ─────────────────────────────────────────────
Players.PlayerAdded:Connect(function(player)
    playerStates[player] = GameState.WAITING
    playerCheckpoints[player] = 0
end)

Players.PlayerRemoving:Connect(function(player)
    playerStates[player] = nil
    playerCheckpoints[player] = nil
end)
```

---

## 🕐 Step 2 — Timer Script (Server-Authoritative)

The timer **must run on the server** (not the client) so players can't cheat.

Create another Script in `ServerScriptService` called `TimerService`:

```lua
-- TimerService.lua (ServerScript)
-- Server-authoritative countdown timer

local RunService = game:GetService("RunService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local LEVEL_TIME = 60
local timerRemaining = LEVEL_TIME
local timerRunning = false

local timerTickEvent = Instance.new("RemoteEvent")
timerTickEvent.Name = "TimerTick"
timerTickEvent.Parent = ReplicatedStorage

-- Start timer (called when game state becomes RUNNING)
local function startTimer()
    timerRemaining = LEVEL_TIME
    timerRunning = true
end

-- Stop timer
local function stopTimer()
    timerRunning = false
end

-- Reset timer (called when state becomes WAITING)
local function resetTimer()
    timerRemaining = LEVEL_TIME
    timerRunning = false
end

-- Timer tick — runs every second on server
RunService.Heartbeat:Connect(function()
    if not timerRunning then return end

    -- Use a simple tick counter instead of Heartbeat (Heartbeat is too fast)
    task.wait(1)
    if not timerRunning then return end

    timerRemaining = timerRemaining - 1
    timerTickEvent:FireAllClients(timerRemaining)

    if timerRemaining <= 0 then
        timerRunning = false
        -- Kill all running players
        local Players = game:GetService("Players")
        for _, player in ipairs(Players:GetPlayers()) do
            if _G.GameState and _G.GameState.RUNNING then
                ReplicatedStorage:WaitForChild("KillPlayer"):FireServer()
            end
        end
    end
end)

-- Wire into GameManager state changes
ReplicatedStorage:WaitForChild("StateChanged").OnServerEvent:Connect(function(player, data)
    if data and data.state then
        if data.state == "running" then
            startTimer()
        elseif data.state == "waiting" or data.state == "finished" then
            resetTimer()
        end
    end
end)

_G.timerService = {
    start = startTimer,
    stop = stopTimer,
    reset = resetTimer,
    getRemaining = function() return timerRemaining end
}
```

> **Why server-authoritative?** If the timer runs on the client, a hacker can freeze it. The server is the source of truth.

---

## 🚪 Step 3 — Start Portal Trigger

Go back to your `StartPortal` from Session 1. Add a **Script** inside it:

```lua
-- StartPortal trigger
local portal = script.Parent
local ReplicatedStorage = game:GetService("ReplicatedStorage")

portal.Touched:Connect(function(hit)
    local humanoid = hit.Parent:FindFirstChild("Humanoid")
    if not humanoid then return end

    local player = game.Players:GetPlayerFromCharacter(hit.Parent)
    if not player then return end

    -- Fire the server to start the run
    ReplicatedStorage:WaitForChild("StartRun"):FireServer()
end)
```

---

## 🏁 Step 4 — Finish Portal Trigger

Same thing for `FinishPortal`:

```lua
-- FinishPortal trigger
local portal = script.Parent
local ReplicatedStorage = game:GetService("ReplicatedStorage")

portal.Touched:Connect(function(hit)
    local humanoid = hit.Parent:FindFirstChild("Humanoid")
    if not humanoid then return end

    local player = game.Players:GetPlayerFromCharacter(hit.Parent)
    if not player then return end

    ReplicatedStorage:WaitForChild("FinishRun"):FireServer()
end)
```

---

## 🏷️ Step 5 — Checkpoints

Place checkpoint parts throughout your level. Give each a unique number.

1. Insert a Part between platforms, name it `Checkpoint1`
2. Set BrickColor to `Bright yellow`, Material `Neon`
3. Add a Script:

```lua
-- Checkpoint trigger
local checkpointId = 1  -- change this for each checkpoint
local portal = script.Parent
local ReplicatedStorage = game:GetService("ReplicatedStorage")

portal.Touched:Connect(function(hit)
    local humanoid = hit.Parent:FindFirstChild("Humanoid")
    if not humanoid then return end

    local player = game.Players:GetPlayerFromCharacter(hit.Parent)
    if not player then return end

    ReplicatedStorage:WaitForChild("SaveCheckpoint"):FireServer(checkpointId)

    -- Visual feedback: flash the checkpoint
    local originalColor = portal.BrickColor
    portal.BrickColor = Color3.new(0, 1, 0)  -- flash green
    task.delay(0.5, function()
        portal.BrickColor = originalColor
    end)
end)
```

For Checkpoint2 use `checkpointId = 2`, etc.

---

## 🖥️ Step 6 — HUD (Timer Display on Screen)

Create a LocalScript in `StarterGui` called `HUDController`:

```lua
-- HUDController.lua (LocalScript in StarterGui)
-- Shows timer, game state overlay

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- Create HUD elements
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "GameHUD"
screenGui.ResetOnSpawn = false
screenGui.Parent = playerGui

-- Timer label
local timerLabel = Instance.new("TextLabel")
timerLabel.Name = "TimerLabel"
timerLabel.Size = UDim2.new(0, 200, 0, 60)
timerLabel.Position = UDim2.new(0.5, -100, 0, 20)
timerLabel.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
timerLabel.BackgroundTransparency = 0.5
timerLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
timerLabel.TextScaled = true
timerLabel.Font = Enum.Font.GothamBold
timerLabel.Text = "60"
timerLabel.Parent = screenGui

-- State label (START / FINISH / DEAD)
local stateLabel = Instance.new("TextLabel")
stateLabel.Name = "StateLabel"
stateLabel.Size = UDim2.new(0, 400, 0, 80)
stateLabel.Position = UDim2.new(0.5, -200, 0.4, -40)
stateLabel.BackgroundTransparency = 1
stateLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
stateLabel.TextScaled = true
stateLabel.Font = Enum.Font.GothamBold
stateLabel.Text = ""
stateLabel.Parent = screenGui

-- Listen for timer ticks
local timerTickEvent = ReplicatedStorage:WaitForChild("TimerTick")
timerTickEvent.OnClientEvent:Connect(function(timeRemaining)
    timerLabel.Text = tostring(math.max(0, timeRemaining))

    -- Turn red when low on time
    if timeRemaining <= 10 then
        timerLabel.TextColor3 = Color3.fromRGB(255, 50, 50)
    else
        timerLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    end
end)

-- Listen for state changes
local stateChangedEvent = ReplicatedStorage:WaitForChild("StateChanged")
stateChangedEvent.OnClientEvent:Connect(function(data)
    local state = data.state

    if state == "waiting" then
        stateLabel.Text = ""
    elseif state == "running" then
        stateLabel.Text = ""
    elseif state == "finished" then
        stateLabel.Text = "🎉 FINISHED!"
        stateLabel.TextColor3 = Color3.fromRGB(50, 255, 50)
    elseif state == "dead" then
        stateLabel.Text = "💀 TIME'S UP!"
        stateLabel.TextColor3 = Color3.fromRGB(255, 50, 50)
    end

    -- Fade out state label after 2 seconds
    if state == "finished" or state == "dead" then
        task.delay(2, function()
            local tween = TweenService:Create(stateLabel, TweenInfo.new(1), {TextTransparency = 1})
            tween:Play()
        end)
    end
end)
```

---

## ✅ Session 3 Checklist

- [ ] `GameManager` server script with WAITING / RUNNING / FINISHED / DEAD states
- [ ] `TimerService` server script with 60-second countdown
- [ ] Start portal fires `StartRun` RemoteEvent
- [ ] Finish portal fires `FinishRun` RemoteEvent
- [ ] At least 2 checkpoints placed in the level
- [ ] `HUDController` shows timer on screen
- [ ] Timer turns red when ≤10 seconds
- [ ] State labels ("FINISHED!", "TIME'S UP!") display on game end
- [ ] Player respawns to start after death

---

## 🧠 Key Concepts Learned

| Concept | What It Does |
|---------|--------------|
| **State machine** | Clean transitions between well-defined states — prevents invalid behavior |
| **RemoteEvent** | Server → Client (fire) or Client → Server (fire with OnServerEvent) |
| **RemoteFunction** | Client → Server request/response (OnServerInvoke) |
| **Server-authoritative timer** | Prevents cheating — server owns the truth |
| **TweenService** | Animates UI elements (fade out state labels) |
| **Checkpoint system** | Save furthest progress, respawn at last checkpoint |

---

## 🔗 Session 4 Preview

Next session: **Hazards & Death**  
You'll add spike traps, fall-death zones (pits), and a proper death animation. Then wire up the respawn system to respect checkpoints.
