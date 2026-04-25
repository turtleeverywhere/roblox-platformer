# 💀 Session 4: Hazards, Death & Respawn

**Goal:** Add spike traps, fall-death zones, damage sources, death animation, and proper checkpoint-aware respawn.

**Time:** ~60–90 min  
**Files created:** `sessions/04-hazards.md`  
**Prerequisites:** Sessions 1–3 complete

---

## ☠️ What Makes a Platformer Dangerous?

Every good platformer has ways to die:
- **Spikes** — instant damage on touch
- **Pits** — fall below a threshold Y position
- **Moving hazards** — crushing platforms, swinging pendulums
- **Timed doors** — close on you if you're too slow

Today we cover the first three.

---

## 🩸 Step 1 — Damage System (Server-Side)

Create `DamageService` in `ServerScriptService`:

```lua
-- DamageService.lua (ServerScript)
-- Handles all sources of damage and death

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local KillPlayer remote = ReplicatedStorage:WaitForChild("KillPlayer")

-- Generic damage function
local function damagePlayer(player, source)
    local character = player.Character
    if not character then return end

    local humanoid = character:FindFirstChild("Humanoid")
    if not humanoid or humanoid.Health <= 0 then return end

    print("[DamageService] " .. player.Name .. " hit by " .. tostring(source))
    humanoid:TakeDamage(humanoid.MaxHealth)  -- instant kill
end

-- Wire up KillPlayer remote
KillPlayer.OnServerEvent:Connect(function(player, reason)
    damagePlayer(player, reason or "unknown")
end)

-- Expose globally
_G.damagePlayer = damagePlayer
```

---

## 📐 Step 2 — Spike Hazard

Spikes are a classic. Create a **Part** in the workspace, shape it like a spike:

1. Part → size `8, 2, 8`, position between Platform2 and Platform3
2. Name it `Spikes`
3. Material: `Metal`, BrickColor: `Dark stone grey`
4. Add small triangular "spike" parts on top, or just use the base part with a `CorrodedMetal` material

Now add the trigger Script:

```lua
-- Spikes hazard
local spikes = script.Parent
local ReplicatedStorage = game:GetService("ReplicatedStorage")

spikes.Touched:Connect(function(hit)
    local humanoid = hit.Parent:FindFirstChild("Humanoid")
    if not humanoid then return end

    local player = game.Players:GetPlayerFromCharacter(hit.Parent)
    if not player then return end

    -- Kill the player
    local KillPlayer remote = ReplicatedStorage:WaitForChild("KillPlayer")
    KillPlayer:FireServer("spikes")
end)
```

> **Pro tip:** Set the spike Part's `CanCollide` to `true` so players physically can't walk through it.

---

## 🕳️ Step 3 — Fall Death Zone (The Pit)

The simplest and most brutal hazard: if the player falls below a certain Y, they die.

Create a **Part** at the bottom of the world:

1. Part → size `200, 1, 200`
2. Position: `0, -50, 30` (far below the level)
3. Name it `DeathZone`
4. Material: `Air` (invisible), set `Transparency = 1`, `CanCollide = false`

Add a **Script** that checks Y position every frame:

```lua
-- DeathZone: kills any player that falls below Y = -20
local MIN_Y = -20

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local function checkPlayerY(player)
    local character = player.Character
    if not character then return end

    local rootPart = character:FindFirstChild("HumanoidRootPart")
    if not rootPart then return end

    if rootPart.Position.Y < MIN_Y then
        local KillPlayer remote = ReplicatedStorage:WaitForChild("KillPlayer")
        KillPlayer:FireServer("pit")
    end
end

RunService.Heartbeat:Connect(function()
    for _, player in ipairs(Players:GetPlayers()) do
        checkPlayerY(player)
    end
end)
```

---

## ⚡ Step 4 — Moving Crusher Platform

A platform that moves up and down, crushing the player against the ceiling.

1. Create a Part: `CrusherPlatform`, size `8, 1, 8`, position near the ceiling above Platform4
2. BrickColor: `Bright red`, Material: `Neon`
3. Add this Script:

```lua
-- CrusherPlatform: moves up and down, kills on contact
local platform = script.Parent
local TweenService = game:GetService("TweenService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local originalY = platform.Position.Y
local CRUSH_Y = originalY + 3   -- moves up toward ceiling
local REST_Y = originalY       -- returns to original position
local CRUSH_SPEED = 0.3        -- fast crush = dangerous

local tweenInfo = TweenInfo.new(
    CRUSH_SPEED,
    Enum.EasingStyle.Quad,
    Enum.EasingDirection.In,   -- fast at start
    -1,                         -- infinite loop
    true                        -- reverse (ping-pong)
)

local goal = {}
goal.Position = Vector3.new(originalY, CRUSH_Y, platform.Position.Z)

local tween = TweenService:Create(platform, tweenInfo, {Position = Vector3.new(platform.Position.X, CRUSH_Y, platform.Position.Z)})
tween:Play()

-- Damage while crushing
platform.Touched:Connect(function(hit)
    local humanoid = hit.Parent:FindFirstChild("Humanoid")
    if not humanoid then return end

    -- Only damage if the platform is moving UP (crushing)
    if platform.Position.Y > originalY + 1 then
        local KillPlayer remote = ReplicatedStorage:WaitForChild("KillPlayer")
        KillPlayer:FireServer("crusher")
    end
end)
```

---

## ☠️ Step 5 — Death Animation & Sound

When the player dies, we want:
1. A death sound
2. A brief pause
3. Respawn at the right place

Add to `StarterCharacterScripts` a **LocalScript** called `DeathController`:

```lua
-- DeathController.lua (LocalScript)
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- Death screen overlay
local deathOverlay = Instance.new("ScreenGui")
deathOverlay.Name = "DeathOverlay"
deathOverlay.ResetOnSpawn = true
deathOverlay.Parent = playerGui

local deathFrame = Instance.new("Frame")
deathFrame.Size = UDim2.new(1, 0, 1, 0)
deathFrame.BackgroundColor3 = Color3.fromRGB(139, 0, 0)
deathFrame.BackgroundTransparency = 1
deathFrame.BorderSizePixel = 0
deathFrame.Parent = deathOverlay

local deathText = Instance.new("TextLabel")
deathText.Size = UDim2.new(0, 400, 0, 80)
deathText.Position = UDim2.new(0.5, -200, 0.45, 0)
deathText.BackgroundTransparency = 1
deathText.TextColor3 = Color3.fromRGB(255, 255, 255)
deathText.TextScaled = true
deathText.Font = Enum.Font.GothamBold
deathText.Text = "💀 WASTED"
deathText.TextTransparency = 1
deathText.Parent = deathFrame

-- Death sound
local deathSound = Instance.new("Sound")
deathSound.SoundId = "rbxassetid://9125402865"  -- classic death sound
deathSound.Volume = 0.8
deathSound.Parent = deathFrame

-- Listen for state changes (from GameManager)
local stateChangedEvent = ReplicatedStorage:WaitForChild("StateChanged")
stateChangedEvent.OnClientEvent:Connect(function(data)
    if data.state == "dead" then
        deathSound:Play()

        -- Fade in the death overlay
        local fadeIn = TweenService:Create(deathFrame, TweenInfo.new(0.3), {
            BackgroundTransparency = 0.4
        })
        local textFadeIn = TweenService:Create(deathText, TweenInfo.new(0.3), {
            TextTransparency = 0
        })
        fadeIn:Play()
        textFadeIn:Play()

        -- Fade out after 1 second
        task.delay(1, function()
            local fadeOut = TweenService:Create(deathFrame, TweenInfo.new(0.5), {
                BackgroundTransparency = 1
            })
            local textFadeOut = TweenService:Create(deathText, TweenInfo.new(0.5), {
                TextTransparency = 1
            })
            fadeOut:Play()
            textFadeOut:Play()
        end)
    end
end)
```

---

## 🔄 Step 6 — Respawn Logic (Checkpoint-Aware)

Update the respawn to go to the last checkpoint, not always to the start:

```lua
-- In GameManager.lua — update the respawn function
-- Instead of player:LoadCharacter(), find the checkpoint position

local function respawnAtCheckpoint(player)
    local checkpointId = playerCheckpoints[player] or 0
    local spawnPosition

    if checkpointId == 0 or checkpointId == nil then
        -- Spawn at start
        spawnPosition = Vector3.new(0, 3, 0)
    else
        -- Look up checkpoint position (Session 3 had CheckpointParts list)
        spawnPosition = _G.CheckpointPositions and _G.CheckpointPositions[checkpointId]
        if not spawnPosition then
            spawnPosition = Vector3.new(0, 3, 0)  -- fallback to start
        end
    end

    player:LoadCharacter()

    -- Move to checkpoint after LoadCharacter finishes
    task.delay(0.1, function()
        local character = player.Character
        if character then
            local rootPart = character:FindFirstChild("HumanoidRootPart")
            if rootPart then
                rootPart.CFrame = CFrame.new(spawnPosition)
            end
        end
    end)

    setState(player, GameState.WAITING)
end
```

> **How checkpoints store positions:** In Session 3, each checkpoint part's Script sets its position in `_G.CheckpointPositions[checkpointId] = part.Position`. We'll wire this up properly now.

Add this to each checkpoint script (update the Session 3 version):

```lua
-- Save position globally for respawn
_G.CheckpointPositions = _G.CheckpointPositions or {}
_G.CheckpointPositions[checkpointId] = portal.Position
```

---

## 🎨 Step 7 — Visual Polish for Hazards

Add **proximity warning** for crusher platforms — they glow brighter as they descend:

```lua
-- In the CrusherPlatform script, update the Touched handler:
local flashCount = 0
platform.Touched:Connect(function(hit)
    flashCount = flashCount + 1
    local thisFlash = flashCount
    platform.BrickColor = Color3.fromRGB(255, 0, 0)
    task.delay(0.1, function()
        if thisFlash == flashCount then
            platform.BrickColor = Color3.fromRGB(139, 0, 0)
        end
    end)
end)
```

For spikes: add a red glowing particle emitter. Right-click the Spikes part → Insert Object → **ParticleEmitter**, set `Color` to orange/red, `Size` small, `Rate` to 10.

---

## ✅ Session 4 Checklist

- [ ] `DamageService` server script (generic damage function)
- [ ] Spikes placed between platforms, kills on touch
- [ ] `DeathZone` at Y=-50, kills all players below threshold
- [ ] CrusherPlatform moving up/down above a platform
- [ ] `DeathController` LocalScript with red overlay + death sound
- [ ] Death overlay fades in on death, fades out after 1s
- [ ] Respawn goes to last checkpoint (or start if none)
- [ ] `_G.CheckpointPositions` populated by checkpoint scripts

---

## 🧠 Key Concepts Learned

| Concept | What It Does |
|---------|--------------|
| **CanCollide** | Physical collision — `true` = solid, `false` = ghost |
| **Heartbeat loop** | Checking Y position every frame for pit death |
| **TweenService ping-pong** | Infinite back-and-forth animation for crushers |
| **Death overlay** | LocalScript UI — shows instantly on client, no lag |
| **ParticleEmitter** | Visual effects on parts (sparks, smoke, glow) |
| **TakeDamage vs SetHealth** | `TakeDamage` triggers death at 0; `SetHealth(0)` bypasses it |

---

## 🔗 Session 5 Preview

Next session: **Timer System Deep Dive**  
You'll polish the timer display, add a best-time tracker, implement a proper HUD with coin counter, and add a countdown before the run starts.
