# 🪙 Session 6: Collectible Coins

**Goal:** Create coin parts throughout the level, collection mechanics with feedback (sound + particles), coin counter in HUD.

**Time:** ~60 min  
**Files created:** `sessions/06-coins.md`  
**Prerequisites:** Sessions 1–5 complete

---

## 🎯 What Makes Coins Feel Good?

A good coin feels rewarding:
- **Sparkle particles** orbiting the coin
- **Chime sound** on collection
- **Float animation** (bobbing up and down)
- **Collect effect** (coin scales up then disappears)
- **Progress indicator** (coin counter in HUD)

---

## 🪙 Step 1 — Coin Template (ReplicatedStorage)

Rather than creating each coin manually, make a template in `ReplicatedStorage`:

1. Right-click `ReplicatedStorage` → Insert Object → **Folder**, name it `CoinTemplates`
2. Inside it, create one **Part** named `CoinTemplate`:
   - Size: `1, 1, 0.2` (flat disc)
   - Shape: `Ball` (in Properties, set `Shape = Enum.PartType.Ball`)
   - Actually: size `1, 1, 0.3`, Shape = `Ball` → looks like a coin
   - BrickColor: `Bright yellow`, Material: `Neon`
   - Anchored: `true`, CanCollide: `false`

3. Add a **ParticleEmitter** to it for sparkle:
   - Right-click CoinTemplate → Insert Object → **ParticleEmitter**
   - Properties: `Color` → `ColorSequence` with yellow/orange
   - `Size` → `NumberSequence` 0.2 → 0
   - `Lifetime` → 0.5–1
   - `Rate` → 20 (particles per second)
   - `Speed` → 1–3
   - `Spin` → 0–360 (random spin)
   - `Texture` → (optional) `rbxassetid://` a sparkle texture
   - `EmitKeyframes` → leave empty

4. Add a **PointLight** for glow: right-click → **PointLight**, `Brightness = 1`, `Range = 8`, `Color = yellow`

5. Add a **BodyFloat** to make it bob:
   - Right-click CoinTemplate → Insert Object → **BodyPosition**
   - `Position` → same as part's Y + 0.5
   - `MaxForce` → `Vector3.new(0, 200, 0)` (only floats on Y)
   - `D` → 20, `P` → 200 (spring constants — tweak for bounciness)

6. Add a **Script** inside for bobbing + rotation:

```lua
-- CoinTemplate Script
local coin = script.Parent
local TweenService = game:GetService("TweenService")

-- Bob up and down
local originalY = coin.Position.Y
local bobTween = TweenService:Create(coin, TweenInfo.new(1, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, true), {
    Position = Vector3.new(originalX or coin.Position.X, originalY + 0.5, originalZ or coin.Position.Z)
})
bobTween:Play()

-- Slow rotation on Y axis
local RunService = game:GetService("RunService")
RunService.Heartbeat:Connect(function(deltaTime)
    coin.CFrame = coin.CFrame * CFrame.Angles(0, math.rad(90) * deltaTime, 0)
end)

-- Save original position (needed for tween)
_G._coinOriginalY = _G._coinOriginalY or {}
_G._coinOriginalY[coin] = originalY
```

> **Note:** This template script is for reference — we actually want the coin to be purely visual/animation and handle collection via a separate server script. Let's simplify: keep the visual effects on the template, but handle collection in a centralized `CoinService`.

---

## 💰 Step 2 — CoinService (Server-Side)

Create `CoinService` in `ServerScriptService`:

```lua
-- CoinService.lua (ServerScript)
-- Manages coin spawning, collection, persistence

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local TweenService = game:GetService("TweenService")
local DataStoreService = game:GetService("DataStoreService")

local COIN_VALUE = 1
local COIN_STORE_KEY = "PlayerCoins"

local coinStore = DataStoreService:GetDataStore(COIN_STORE_KEY)

-- Track active coins in the level (so we know what's collectible)
local activeCoins = {}

-- Remote for coin collection
local coinCollectedEvent = Instance.new("RemoteEvent")
coinCollectedEvent.Name = "CoinCollected"
coinCollectedEvent.Parent = ReplicatedStorage

-- Load player coins from DataStore
local function loadCoins(player)
    local success, data = pcall(function()
        return coinStore:GetAsync(player.UserId)
    end)
    if success then
        return data or 0
    end
    return 0
end

-- Save player coins
local function saveCoins(player, amount)
    pcall(function()
        coinStore:SetAsync(player.UserId, amount)
    end)
end

-- Add coins to player (call this on collection)
local function addCoins(player, amount)
    local current = loadCoins(player)
    local newTotal = current + amount
    saveCoins(player, newTotal)
    return newTotal
end

-- Expose globally
_G.loadCoins = loadCoins
_G.addCoins = addCoins

-- Spawn a coin at a position
local COIN_TEMPLATE = ReplicatedStorage:WaitForChild("CoinTemplates"):WaitForChild("CoinTemplate")

local function spawnCoin(position, coinId)
    local coin = COIN_TEMPLATE:Clone()
    coin.Name = "Coin_" .. tostring(coinId or #activeCoins + 1)
    coin.Position = position
    coin.Anchored = true
    coin.CanCollide = false
    coin.Parent = workspace

    -- Store coinId for tracking
    coin:SetAttribute("CoinId", coinId or #activeCoins + 1)

    -- Bobbing animation
    local originalY = position.Y
    task.spawn(function()
        while coin and coin.Parent do
            local upward = true
            local t = 0
            while coin and coin.Parent do
                t = t + (task.wait() or 0.016)
                local offset = math.sin(t * 2) * 0.4
                if coin and coin.Parent then
                    coin.Position = Vector3.new(position.X, originalY + offset, position.Z)
                end
            end
        end
    end)

    -- Slow rotation
    task.spawn(function()
        local angle = 0
        while coin and coin.Parent do
            task.wait()
            angle = angle + 1
            if coin and coin.Parent then
                coin.CFrame = CFrame.new(position) * CFrame.Angles(0, math.rad(angle % 360), 0)
                -- Sync position (since we use CFrame for rotation but Position for bobbing)
                local currentPos = coin.Position
                coin.CFrame = CFrame.new(currentPos) * CFrame.Angles(0, math.rad(angle % 360), 0)
            end
        end
    end)

    table.insert(activeCoins, coin)
    return coin
end

-- Collect a coin (called when player touches it)
local function collectCoin(player, coin)
    local coinId = coin:GetAttribute("CoinId")

    -- Remove coin from world
    coin:Destroy()

    -- Remove from active list
    for i, c in ipairs(activeCoins) do
        if c == coin or not c.Parent then
            table.remove(activeCoins, i)
            break
        end
    end

    -- Add to player's total
    local newTotal = addCoins(player, COIN_VALUE)

    -- Tell all clients a coin was collected (for effects)
    coinCollectedEvent:FireClient(player, {
        coinId = coinId,
        newTotal = newTotal,
        position = coin.Position
    })

    print("[CoinService] " .. player.Name .. " collected coin " .. coinId .. " (total: " .. newTotal .. ")")
end

-- Wire up touch detection
workspace.Touched:Connect(function(hit, other)
    if not hit:IsA("BasePart") then return end
    if not string.find(hit.Name, "Coin_") then return end

    local humanoid = other.Parent:FindFirstChild("Humanoid")
    if not humanoid then return end

    local player = Players:GetPlayerFromCharacter(other.Parent)
    if not player then return end

    collectCoin(player, hit)
end)

-- Spawn coins for the level
local function setupLevelCoins()
    local coinPositions = {
        -- On/near platforms (sprinkle generously)
        Vector3.new(0, 3, 15),     -- near Platform1
        Vector3.new(5, 4.5, 22),    -- near Platform2
        Vector3.new(2, 4.5, 22),    -- near Platform2 (extra)
        Vector3.new(0, 5, 30),      -- near Platform3
        Vector3.new(-5, 5.5, 38),  -- near Platform4
        Vector3.new(0, 6, 46),     -- near Platform5
        -- Bonus coins (risk/reward — further from safe path)
        Vector3.new(10, 3, 18),
        Vector3.new(-8, 3.5, 25),
        Vector3.new(8, 4, 35),
        -- Finish area bonus
        Vector3.new(0, 3, 58),
        Vector3.new(2, 3, 60),
        Vector3.new(-2, 3, 62),
    }

    for i, pos in ipairs(coinPositions) do
        spawnCoin(pos, i)
    end

    print("[CoinService] Spawned " .. #coinPositions .. " coins")
end

task.defer(setupLevelCoins)  -- run after game fully loads

-- Coin collection remote (server-side listener for remote calls)
ReplicatedStorage.CoinCollected.OnServerEvent:Connect(function(player, coinId)
    -- Already handled by Touched event, but this is for future programmatic collection
end)

print("[CoinService] Ready")
```

---

## 🎵 Step 3 — Collect Sound

Add a collect sound. Instead of hosting an audio file, use a built-in Roblox sound:

```lua
-- Add to HUDController or a separate AudioService
local collectSound = Instance.new("Sound")
collectSound.SoundId = "rbxassetid://5350956997"  -- coin collect chime
collectSound.Volume = 0.8
collectSound.Parent = playerGui

coinCollectedEvent:Connect(function(data)
    collectSound:Play()
    -- Update HUD coin counter
    local coinCountLabel = screenGui:WaitForChild("CoinCount")
    coinCountLabel.Text = "🪙 " .. tostring(data.newTotal)
end)
```

---

## ✨ Step 4 — Collect Particle Effect

When a coin is collected, burst particles:

```lua
-- In HUDController — on coin collected:
coinCollectedEvent.OnClientEvent:Connect(function(data)
    collectSound:Play()

    -- Particle burst at coin position
    local burst = Instance.new("Part")
    burst.Name = "Burst"
    burst.Size = Vector3.new(0, 0, 0)
    burst.Anchored = true
    burst.CanCollide = false
    burst.CFrame = CFrame.new(data.position)
    burst.Parent = workspace

    local emitter = Instance.new("ParticleEmitter")
    emitter.Color = ColorSequence.new(Color3.fromRGB(255, 215, 0))
    emitter.Size = NumberSequence.new(0.5, 0)
    emitter.Lifetime = 0.5
    emitter.Speed = 10
    emitter.SpreadAngle = Vector2.new(360, 360)
    emitter.Parent = burst

    -- Emit burst then destroy
    emitter:Emit(15)
    task.delay(1, function()
        burst:Destroy()
    end)

    -- Update HUD counter
    local coinCountLabel = screenGui:WaitForChild("CoinCount")
    coinCountLabel.Text = "🪙 " .. data.newTotal
end)
```

---

## 🖥️ Step 5 — Coin Counter HUD

Add to `HUDController`:

```lua
-- Coin counter (top-right corner)
local coinCountLabel = Instance.new("TextLabel")
coinCountLabel.Name = "CoinCount"
coinCountLabel.Size = UDim2.new(0, 120, 0, 40)
coinCountLabel.Position = UDim2.new(1, -130, 0, 20)
coinCountLabel.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
coinCountLabel.BackgroundTransparency = 0.5
coinCountLabel.TextColor3 = Color3.fromRGB(255, 215, 0)
coinCountLabel.TextScaled = true
coinCountLabel.Font = Enum.Font.GothamBold
coinCountLabel.Text = "🪙 0"
coinCountLabel.Parent = screenGui

-- Load initial coin count
local function loadInitialCoins()
    local success, data = ReplicatedStorage:WaitForChild("RequestCoins"):InvokeServer()
    if success and data then
        coinCountLabel.Text = "🪙 " .. data.total
    end
end
task.defer(loadInitialCoins)

-- Update on coin collection
coinCollectedEvent.OnClientEvent:Connect(function(data)
    coinCountLabel.Text = "🪙 " .. data.newTotal
end)
```

Add to `CoinService`:

```lua
-- Player coin request handler
local requestCoinsFn = Instance.new("RemoteFunction")
requestCoinsFn.Name = "RequestCoins"
requestCoinsFn.Parent = ReplicatedStorage

requestCoinsFn.OnServerInvoke = function(player)
    return { total = loadCoins(player) }
end
```

---

## ✅ Session 6 Checklist

- [ ] `CoinTemplate` in ReplicatedStorage with ParticleEmitter + PointLight + bob animation
- [ ] `CoinService` server script spawning 12+ coins throughout the level
- [ ] Coins bob up/down and rotate slowly
- [ ] Touch a coin → it's collected, disappears, particle burst fires
- [ ] Collect sound plays (chime)
- [ ] HUD shows 🪙 coin counter, updates on each collection
- [ ] Coins loaded from DataStore on player join (persist across deaths)
- [ ] Coins save to DataStore on collection

---

## 🧠 Key Concepts Learned

| Concept | What It Does |
|---------|--------------|
| **ParticleEmitter** | GPU-driven particles — sparkle, glow, burst effects |
| **BodyPosition** | Physically-based floating (spring physics, affected by gravity) |
| **CFrame.Angles** | Rotating parts precisely around an axis |
| **task.spawn** | Runs a function concurrently (non-blocking) |
| **:Emit()** | Burst a fixed number of particles at once |
| **SetAttribute / GetAttribute** | Store metadata on parts without making new properties |
| **math.sin** | Smooth oscillation for bobbing animation |

---

## 🔗 Session 7 Preview

Next session: **Shop UI**  
Build the in-game shop screen where players spend coins on power-ups, with a proper purchase flow and inventory system.
