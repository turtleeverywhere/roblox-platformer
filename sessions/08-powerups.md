# ⚡ Session 8: Power-Up Effects in Gameplay

**Goal:** Wire purchased power-ups into actual gameplay mechanics — speed boost changes walk speed, double jump enables mid-air jumps, time bonus adds to timer, ghost walk makes you intangible.

**Time:** ~90 min  
**Files created:** `sessions/08-powerups.md`  
**Prerequisites:** Sessions 1–7 complete

---

## 🎮 The Gap Between Buying and Using

Most games get this wrong: you buy a power-up, it sits in your inventory, you forget about it.  
The best platformers make power-ups **feel immediate** and **visually obvious** when active.

---

## 🔌 Step 1 — PowerUpEffectService (Server-Side)

Create `PowerUpEffectService` in `ServerScriptService`:

```lua
-- PowerUpEffectService.lua (ServerScript)
-- Applies and manages active power-up effects on players

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

-- Track active effects per player
local activeEffects = {}

-- Apply a purchased power-up
local function applyPowerUp(player, powerUpId)
    local playerData = _G.GetPlayerData(player)
    if not playerData.activeEffects then
        playerData.activeEffects = {}
    end

    -- Deactivate existing effect of same type (upgrade replaces)
    playerData.activeEffects[powerUpId] = {
        activatedAt = tick(),
        tier = playerData.activeEffects[powerUpId] and playerData.activeEffects[powerUpId].tier or 1
    }

    -- Sync to client for UI display
    syncEffectsToClient(player, playerData.activeEffects)

    print("[PowerUpEffect] " .. player.Name .. " activated " .. powerUpId)
end

-- Remove expired effects
local function tickEffects()
    for _, player in ipairs(Players:GetPlayers()) do
        local playerData = _G.GetPlayerData(player)
        if playerData and playerData.activeEffects then
            for powerUpId, effect in pairs(playerData.activeEffects) do
                local duration = getEffectDuration(powerUpId, effect.tier)
                if duration and (tick() - effect.activatedAt > duration) then
                    playerData.activeEffects[powerUpId] = nil
                    print("[PowerUpEffect] " .. player.Name .. "'s " .. powerUpId .. " expired")
                end
            end
        end
    end
end

-- Duration lookup
local DURATION_MAP = {
    speed_boost   = { 30, 45, 60 },
    double_jump   = { 60, 90, 120 },
    time_bonus    = { 15, 30, 60 },
    magnet        = { 45, 60, 90 },
    ghost         = { 20, 40, 60 },
    shield        = { 999999, 999999, 999999 }, -- shield is hits-based
}

function getEffectDuration(powerUpId, tier)
    local durations = DURATION_MAP[powerUpId]
    if durations then
        return durations[tier] or 0
    end
    return 0
end

-- Sync active effects to client
local function syncEffectsToClient(player, effects)
    local effectsEvent = ReplicatedStorage:WaitForChild("EffectsSync")
    effectsEvent:FireClient(player, effects)
end

-- Tick every second
RunService.Heartbeat:Connect(function()
    task.wait(1)
    tickEffects()
end)

-- Remote: client activates a power-up they own
local activateRemote = ReplicatedStorage:WaitForChild("ActivatePowerUp")
activateRemote.OnServerInvoke = function(player, powerUpId)
    applyPowerUp(player, powerUpId)
    return { success = true }
end

-- Remote: server pushes effect status to client
local effectsSync = Instance.new("RemoteEvent")
effectsSync.Name = "EffectsSync"
effectsSync.Parent = ReplicatedStorage

-- On player join, clear effects
Players.PlayerAdded:Connect(function(player)
    local playerData = _G.GetPlayerData(player)
    playerData.activeEffects = {}
end)

print("[PowerUpEffectService] Ready")
```

---

## 🏃 Step 2 — Speed Boost (Modify PlayerController)

Update `PlayerController` to check for active speed boost:

```lua
-- At the top of Heartbeat, add effect checking:
local function getSpeedMultiplier(player)
    local playerData = _G.GetPlayerData(player)
    if playerData and playerData.activeEffects and playerData.activeEffects.speed_boost then
        local tier = playerData.activeEffects.speed_boost.tier or 1
        local multipliers = { 1.25, 1.5, 2.0 }
        return multipliers[tier] or 1
    end
    return 1
end

-- In Heartbeat, replace WALK_SPEED usage:
local speedMult = getSpeedMultiplier(player)
local effectiveWalkSpeed = WALK_SPEED * speedMult

-- And add a visual trail when speed boosted:
if speedMult > 1 then
    -- Add trail particles to character
    local character = player.Character
    if character then
        -- Simple speed lines (just a fast color shift)
        local humanoidRootPart = character:FindFirstChild("HumanoidRootPart")
        if humanoidRootPart then
            -- We'll add a simple body velocity for a dash effect
        end
    end
end
```

For the speed boost visual, add a **LocalScript** `SpeedBoostEffect` to `StarterCharacterScripts`:

```lua
-- SpeedBoostEffect.lua (LocalScript)
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local player = Players.LocalPlayer
local effectsSync = ReplicatedStorage:WaitForChild("EffectsSync")
local isActive = false
local UI = nil

-- Create speed boost indicator
local function createIndicator()
    local playerGui = player:WaitForChild("PlayerGui")

    local indicator = Instance.new("TextLabel")
    indicator.Name = "SpeedBoostIndicator"
    indicator.Size = UDim2.new(0, 200, 0, 30)
    indicator.Position = UDim2.new(0.5, -100, 0, 65)
    indicator.BackgroundTransparency = 1
    indicator.Text = "⚡ SPEED BOOST"
    indicator.TextColor3 = Color3.fromRGB(255, 200, 50)
    indicator.TextScaled = true
    indicator.Font = Enum.Font.GothamBold
    indicator.TextTransparency = 1
    indicator.Parent = playerGui:FindFirstChild("GameHUD")

    return indicator
end

local indicator = createIndicator()

effectsSync.OnClientEvent:Connect(function(effects)
    if effects and effects.speed_boost then
        isActive = true
        indicator.TextTransparency = 0
        indicator.Text = "⚡ SPEED BOOST x" .. ({1.25, 1.5, 2.0})[effects.speed_boost.tier or 1]
    else
        isActive = false
        indicator.TextTransparency = 1
    end
end)
```

---

## 🦘 Step 3 — Double Jump

Add extra jump logic to `PlayerController`:

```lua
-- Add state for double jump charges
local doubleJumpCharges = 0
local MAX_DOUBLE_JUMP_CHARGES = 3  -- will be set by power-up

-- In the jump logic section:
if jumpPressed and canJump then
    rootPart.AssemblyLinearVelocity = Vector3.new(
        currentVelocity.X,
        JUMP_FORCE,
        currentVelocity.Z
    )
    isGrounded = false
    coyoteTimer = 0
    wasGrounded = false
elseif jumpPressed and not isGrounded and not canJump and doubleJumpCharges > 0 then
    -- Double jump!
    rootPart.AssemblyLinearVelocity = Vector3.new(
        currentVelocity.X,
        JUMP_FORCE * 0.85,  -- slightly weaker than ground jump
        currentVelocity.Z
    )
    doubleJumpCharges = doubleJumpCharges - 1
    print("[PlayerController] Double jump! " .. doubleJumpCharges .. " charges left")
end
jumpPressed = false

-- In getSpeedMultiplier area, add getDoubleJumpCharges:
local function getDoubleJumpCharges(player)
    local playerData = _G.GetPlayerData(player)
    if playerData and playerData.activeEffects and playerData.activeEffects.double_jump then
        local tier = playerData.activeEffects.double_jump.tier or 1
        local charges = { 1, 2, 3 }
        return charges[tier] or 0
    end
    return 0
end

-- At end of script (or in a separate tick), update charges:
-- (Best to do this in a separate loop since we need playerData refresh)
task.spawn(function()
    while true do
        task.wait(0.5)
        local currentCharges = getDoubleJumpCharges(player)
        if currentCharges > doubleJumpCharges then
            doubleJumpCharges = currentCharges
        end
    end
end)
```

---

## ⏱️ Step 4 — Time Bonus

When the player activates time bonus, add seconds to the running timer:

```lua
-- In PowerUpEffectService — modify applyPowerUp for time_bonus:
if powerUpId == "time_bonus" then
    local tier = playerData.activeEffects[powerUpId].tier or 1
    local extraSeconds = ({ 15, 30, 60 })[tier]
    _G.currentLevelTime = _G.currentLevelTime + extraSeconds
    print("[PowerUpEffect] Added " .. extraSeconds .. "s to timer")
end
```

---

## 👻 Step 5 — Ghost Walk (Intangibility)

Ghost walk makes you pass through hazards. Add a `CanCollide = false` to the character's body parts, but this is tricky because it breaks normal physics.

Better approach: track "ghost mode" in player data and check it in hazard scripts:

```lua
-- In PlayerController (or a separate GhostEffect script):
local function isGhostMode(player)
    local playerData = _G.GetPlayerData(player)
    return playerData and playerData.activeEffects and playerData.activeEffects.ghost ~= nil
end

-- Expose globally
_G.isGhostMode = isGhostMode

-- In hazards (Spikes, DeathZone, Crusher):
-- Modify the touch handler:
local function isGhost(player)
    return _G.isGhostMode and _G.isGhostMode(player) or false
end

-- In CrusherPlatform touch handler:
if isGhost(player) then return end  -- ghost player passes through
```

For a cleaner visual: make the character's parts transparent when ghost mode is active. Create `GhostEffect` LocalScript:

```lua
-- GhostEffect.lua (LocalScript)
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local effectsSync = ReplicatedStorage:WaitForChild("EffectsSync")

effectsSync.OnClientEvent:Connect(function(effects)
    if effects and effects.ghost then
        -- Make character parts semi-transparent
        for _, part in ipairs(character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.LocalTransparencyModifier = 0.5
            end
        end
    else
        -- Restore
        for _, part in ipairs(character:GetDescendants()) do
            if part:IsA("BasePart") then
                part.LocalTransparencyModifier = 0
            end
        end
    end
end)
```

---

## 🛡️ Step 6 — Shield (Survive One Hit)

Shield absorbs one hit. Modify `DamageService`:

```lua
-- In DamageService:
local function damagePlayer(player, source)
    local playerData = _G.GetPlayerData(player)

    -- Check for shield
    if playerData and playerData.activeEffects and playerData.activeEffects.shield then
        local shieldTier = playerData.activeEffects.shield.tier or 1
        local hits = ({ 1, 2, 3 })[shieldTier]

        -- Consume one hit
        playerData.activeEffects.shield.absorbed = (playerData.activeEffects.shield.absorbed or 0) + 1

        if playerData.activeEffects.shield.absorbed >= hits then
            playerData.activeEffects.shield = nil  -- shield depleted
        end

        print("[DamageService] Shield absorbed hit from " .. source)
        -- Notify client of shield pop
        local ReplicatedStorage = game:GetService("ReplicatedStorage")
        ReplicatedStorage:WaitForChild("ShieldPop"):FireClient(player)
        return  -- no damage taken
    end

    -- Normal damage
    local character = player.Character
    if not character then return end
    local humanoid = character:FindFirstChild("Humanoid")
    if not humanoid or humanoid.Health <= 0 then return end

    humanoid:TakeDamage(humanoid.MaxHealth)
end
```

Create the shield pop notification in `HUDController`:

```lua
local shieldPop = Instance.new("RemoteEvent")
shieldPop.Name = "ShieldPop"
shieldPop.Parent = ReplicatedStorage

shieldPop.OnClientEvent:Connect(function()
    -- Flash screen white briefly
    local shieldFlash = Instance.new("Frame")
    shieldFlash.Size = UDim2.new(1, 0, 1, 0)
    shieldFlash.BackgroundColor3 = Color3.fromRGB(100, 150, 255)
    shieldFlash.BackgroundTransparency = 0.7
    shieldFlash.BorderSizePixel = 0
    shieldFlash.Parent = playerGui

    local TweenService = game:GetService("TweenService")
    local tween = TweenService:Create(shieldFlash, TweenInfo.new(0.3), {
        BackgroundTransparency = 1
    })
    tween:Play()
    tween.Completed:Connect(function()
        shieldFlash:Destroy()
    end)
end)
```

---

## ✅ Session 8 Checklist

- [ ] `PowerUpEffectService` applies effects on activation, expires them over time
- [ ] Speed boost: walk speed multiplied by 1.25/1.5/2.0 based on tier
- [ ] Speed boost visual: "⚡ SPEED BOOST" indicator appears when active
- [ ] Double jump: press Space mid-air to jump again (if charges available)
- [ ] Double jump charges: 1/2/3 based on tier, shown in HUD
- [ ] Time bonus: adds 15/30/60 seconds to running timer on activation
- [ ] Ghost walk: player passes through hazards without dying, character goes semi-transparent
- [ ] Shield: absorbs 1/2/3 hits, screen flashes blue on hit absorbed
- [ ] All active effects shown in HUD with remaining time

---

## 🧠 Key Concepts Learned

| Concept | What It Does |
|---------|--------------|
| **playerData cache** | In-memory per-player state, synced to clients via RemoteEvent |
| **tick()** | Unix timestamp — good for measuring durations and expiration |
| **LocalTransparencyModifier** | Per-player part transparency — doesn't affect other players |
| **task.wait() in loop** | Non-blocking delay in a while-true loop |
| **Effect stacking vs replacing** | Upgrading a power-up replaces the old effect (keeps it clean) |
| **RemoteEvent:FireClient** | Server pushes to specific client (vs FireAllClients) |

---

## 🔗 Session 9 Preview

Next session: **Leaderboard Persistence & Leaderboard UI**  
Polish the leaderboard with searching, filtering, and a proper display of your best times vs global top times.
