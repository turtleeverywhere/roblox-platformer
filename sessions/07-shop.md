# 🛒 Session 7: Shop UI & Power-Up Purchase System

**Goal:** Build the shop screen, display purchasable power-ups with coin prices, handle purchase transactions, show owned items.

**Time:** ~90 min  
**Files created:** `sessions/07-shop.md`  
**Prerequisites:** Sessions 1–6 complete

---

## 🏪 Shop Design

The shop needs to answer:
1. What items are available?
2. How much do they cost?
3. Can I afford it?
4. What does it do?

We'll build a **tier-based shop** — items have levels (I, II, III) with increasing power and cost.

---

## 📋 Step 1 — Define Power-Up Catalog

Create a **ModuleScript** in `ReplicatedStorage` called `PowerUpCatalog`:

```lua
-- PowerUpCatalog.lua (ModuleScript)
-- All available power-ups, their costs, and effects

local PowerUps = {
    {
        id = "speed_boost",
        name = "⚡ Speed Boost",
        description = "Run 25% faster",
        icon = "rbxassetid://6031068420",  -- lightning bolt decal
        tiers = {
            { cost = 10, multiplier = 1.25, duration = 30 },   -- Tier I
            { cost = 25, multiplier = 1.5,  duration = 45 },  -- Tier II
            { cost = 50, multiplier = 2.0,  duration = 60 },   -- Tier III
        }
    },
    {
        id = "double_jump",
        name = "🦘 Double Jump",
        description = "Jump again mid-air",
        icon = "rbxassetid://6031068420",
        tiers = {
            { cost = 15, charges = 1, duration = 60 },    -- Tier I: 1 extra jump
            { cost = 35, charges = 2, duration = 90 },    -- Tier II: 2 extra jumps
            { cost = 60, charges = 3, duration = 120 },    -- Tier III: 3 extra jumps
        }
    },
    {
        id = "time_bonus",
        name = "⏱️ Time Bonus",
        description = "+15 extra seconds",
        icon = "rbxassetid://6031068420",
        tiers = {
            { cost = 20, extraTime = 15 },
            { cost = 40, extraTime = 30 },
            { cost = 75, extraTime = 60 },
        }
    },
    {
        id = "magnet",
        name = "🧲 Coin Magnet",
        description = "Coins are attracted to you",
        icon = "rbxassetid://6031068420",
        tiers = {
            { cost = 30, range = 15, duration = 45 },
            { cost = 60, range = 25, duration = 60 },
            { cost = 100, range = 40, duration = 90 },
        }
    },
    {
        id = "ghost",
        name = "👻 Ghost Walk",
        description = "Walk through hazards",
        icon = "rbxassetid://6031068420",
        tiers = {
            { cost = 50, duration = 20 },
            { cost = 90, duration = 40 },
            { cost = 150, duration = 60 },
        }
    },
    {
        id = "shield",
        name = "🛡️ Shield",
        description = "Survive one hit",
        icon = "rbxassetid://6031068420",
        tiers = {
            { cost = 40, hits = 1 },
            { cost = 80, hits = 2 },
            { cost = 120, hits = 3 },
        }
    }
}

return PowerUps
```

---

## 💳 Step 2 — ShopService (Server-Side)

Create `ShopService` in `ServerScriptService`:

```lua
-- ShopService.lua (ServerScript)
-- Handles purchases, inventory, power-up activation

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local DataStoreService = game:GetService("DataStoreService")

local INVENTORY_KEY = "PlayerInventory"
local inventoryStore = DataStoreService:GetDataStore(INVENTORY_KEY)

-- Load player inventory
local function loadInventory(player)
    local success, data = pcall(function()
        return inventoryStore:GetAsync(player.UserId)
    end)
    if success then
        return data or {}
    end
    return {}
end

-- Save player inventory
local function saveInventory(player, inventory)
    pcall(function()
        inventoryStore:SetAsync(player.UserId, inventory)
    end)
end

-- Purchase a power-up
local function purchasePowerUp(player, powerUpId, tierIndex)
    local PowerUpCatalog = require(ReplicatedStorage:WaitForChild("PowerUpCatalog"))

    -- Find the power-up
    local powerUp = nil
    for _, pu in ipairs(PowerUpCatalog) do
        if pu.id == powerUpId then
            powerUp = pu
            break
        end
    end
    if not powerUp then
        return { success = false, reason = "Unknown power-up" }
    end

    -- Get the tier
    local tier = powerUp.tiers[tierIndex]
    if not tier then
        return { success = false, reason = "Unknown tier" }
    end

    -- Check cost
    local coinTotal = _G.loadCoins(player)
    if coinTotal < tier.cost then
        return { success = false, reason = "Not enough coins" }
    end

    -- Deduct coins
    _G.addCoins(player, -tier.cost)

    -- Add to inventory
    local inventory = loadInventory(player)
    local itemKey = powerUpId .. "_" .. tierIndex

    if not inventory[itemKey] then
        inventory[itemKey] = 0
    end
    inventory[itemKey] = inventory[itemKey] + 1

    saveInventory(player, inventory)

    print("[ShopService] " .. player.Name .. " bought " .. powerUpId .. " tier " .. tierIndex)

    return {
        success = true,
        itemKey = itemKey,
        newBalance = _G.loadCoins(player),
        inventory = inventory
    }
end

-- Activate a power-up (convert inventory item to active effect)
local function activatePowerUp(player, powerUpId)
    local PowerUpCatalog = require(ReplicatedStorage:WaitForChild("PowerUpCatalog"))
    local inventory = loadInventory(player)

    -- Find the owned tier with most charges
    local ownedTier = 0
    for i = 1, 3 do
        local itemKey = powerUpId .. "_" .. i
        if inventory[itemKey] and inventory[itemKey] > 0 then
            ownedTier = i  -- keep updating to highest owned tier
        end
    end

    if ownedTier == 0 then
        return { success = false, reason = "You don't own this power-up" }
    end

    local powerUp = nil
    for _, pu in ipairs(PowerUpCatalog) do
        if pu.id == powerUpId then powerUp = pu; break end
    end
    local tier = powerUp.tiers[ownedTier]

    -- Apply effect (stored in player data for game scripts to check)
    local playerData = _G.GetPlayerData(player)
    if not playerData.activeEffects then playerData.activeEffects = {} end
    playerData.activeEffects[powerUpId] = {
        tier = ownedTier,
        config = tier,
        remainingTime = tier.duration or 999999
    }

    return { success = true, powerUpId = powerUpId, tier = ownedTier }
end

-- Expose functions
_G.purchasePowerUp = purchasePowerUp
_G.activatePowerUp = activatePowerUp
_G.loadInventory = loadInventory

-- Remotes
local purchaseEvent = Instance.new("RemoteFunction")
purchaseEvent.Name = "PurchasePowerUp"
purchaseEvent.Parent = ReplicatedStorage

purchaseEvent.OnServerInvoke = function(player, powerUpId, tierIndex)
    return purchasePowerUp(player, powerUpId, tierIndex)
end

local activateEvent = Instance.new("RemoteFunction")
activateEvent.Name = "ActivatePowerUp"
activateEvent.Parent = ReplicatedStorage

activateEvent.OnServerInvoke = function(player, powerUpId)
    return activatePowerUp(player, powerUpId)
end

local requestInventoryFn = Instance.new("RemoteFunction")
requestInventoryFn.Name = "RequestInventory"
requestInventoryFn.Parent = ReplicatedStorage

requestInventoryFn.OnServerInvoke = function(player)
    return loadInventory(player)
end

-- Player data cache (for active effects)
_G.playerDataCache = {}
_G.GetPlayerData = function(player)
    if not _G.playerDataCache[player.UserId] then
        _G.playerDataCache[player.UserId] = {}
    end
    return _G.playerDataCache[player.UserId]
end

print("[ShopService] Ready")
```

---

## 🖥️ Step 3 — Shop UI (LocalScript)

Create `ShopUI` in `StarterGui`:

```lua
-- ShopUI.lua (LocalScript)
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

local PowerUpCatalog = require(ReplicatedStorage:WaitForChild("PowerUpCatalog"))

-- State
local currentCoins = 0
local inventory = {}

-- Main shop screen
local screenGui = Instance.new("ScreenGui")
screenGui.Name = "ShopUI"
screenGui.ResetOnSpawn = false
screenGui.Enabled = false
screenGui.Parent = playerGui

-- Background
local bg = Instance.new("Frame")
bg.Size = UDim2.new(0.9, 0, 0.85, 0)
bg.Position = UDim2.new(0.05, 0, 0.075, 0)
bg.BackgroundColor3 = Color3.fromRGB(20, 20, 35)
bg.BackgroundTransparency = 0.05
bg.BorderSizePixel = 0
bg.Parent = screenGui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 12)
corner.Parent = bg

-- Header
local header = Instance.new("Frame")
header.Size = UDim2.new(1, 0, 0, 60)
header.BackgroundColor3 = Color3.fromRGB(40, 40, 70)
header.BackgroundTransparency = 0.3
header.BorderSizePixel = 0
header.Parent = bg

local headerCorner = Instance.new("UICorner")
headerCorner.CornerRadius = UDim.new(0, 12)
headerCorner.Parent = header

-- Shrink bottom corners of header
-- (Use UICorners creatively, or use a separate frame for this)

local shopTitle = Instance.new("TextLabel")
shopTitle.Size = UDim2.new(0.6, 0, 1, 0)
shopTitle.Position = UDim2.new(0.05, 0, 0, 0)
shopTitle.BackgroundTransparency = 1
shopTitle.Text = "🛒 POWER-UP SHOP"
shopTitle.TextColor3 = Color3.fromRGB(255, 255, 255)
shopTitle.TextScaled = true
shopTitle.Font = Enum.Font.GothamBold
shopTitle.TextXAlignment = Enum.TextXAlignment.Left
shopTitle.Parent = header

local coinDisplay = Instance.new("TextLabel")
coinDisplay.Name = "CoinDisplay"
coinDisplay.Size = UDim2.new(0.3, 0, 1, 0)
coinDisplay.Position = UDim2.new(0.65, 0, 0, 0)
coinDisplay.BackgroundTransparency = 1
coinDisplay.Text = "🪙 0"
coinDisplay.TextColor3 = Color3.fromRGB(255, 215, 0)
coinDisplay.TextScaled = true
coinDisplay.Font = Enum.Font.GothamBold
coinDisplay.TextXAlignment = Enum.TextXAlignment.Right
coinDisplay.Parent = header

local closeBtn = Instance.new("TextButton")
closeBtn.Size = UDim2.new(0, 40, 0, 40)
closeBtn.Position = UDim2.new(1, -50, 0, 10)
closeBtn.BackgroundColor3 = Color3.fromRGB(180, 60, 60)
closeBtn.Text = "✕"
closeBtn.TextColor3 = Color3.fromRGB(255, 255, 255)
closeBtn.Font = Enum.Font.GothamBold
closeBtn.Parent = header
closeBtn.MouseButton1Click:Connect(function()
    screenGui.Enabled = false
end)

-- Scrollable item list
local scrollFrame = Instance.new("ScrollingFrame")
scrollFrame.Size = UDim2.new(0.96, 0, 0.85, 0)
scrollFrame.Position = UDim2.new(0.02, 0, 0.07, 0)
scrollFrame.BackgroundTransparency = 1
scrollFrame.ScrollBarThickness = 6
scrollFrame.Parent = bg

local listLayout = Instance.new("UIGridLayout")
listLayout.CellPadding = UDim2.new(0, 10, 0, 10)
listLayout.CellSize = UDim2.new(0, 280, 0, 160)
listLayout.Parent = scrollFrame

-- Open shop button (in HUD)
local function createShopButton()
    local hud = playerGui:FindFirstChild("GameHUD")
    if not hud then return end

    local btn = Instance.new("TextButton")
    btn.Name = "ShopBtn"
    btn.Size = UDim2.new(0, 50, 0, 50)
    btn.Position = UDim2.new(1, -130, 0, 70)
    btn.BackgroundColor3 = Color3.fromRGB(80, 50, 120)
    btn.Text = "🛒"
    btn.TextScaled = true
    btn.Font = Enum.Font.GothamBold
    btn.Parent = hud

    btn.MouseButton1Click:Connect(function()
        refreshShop()
        screenGui.Enabled = true
    end)
end

-- Build a power-up card
local function createPowerUpCard(powerUp)
    local card = Instance.new("Frame")
    card.BackgroundColor3 = Color3.fromRGB(35, 35, 55)
    card.BorderSizePixel = 0
    card.Parent = scrollFrame

    local cardCorner = Instance.new("UICorner")
    cardCorner.CornerRadius = UDim.new(0, 8)
    cardCorner.Parent = card

    -- Name
    local nameLabel = Instance.new("TextLabel")
    nameLabel.Size = UDim2.new(1, -20, 0, 30)
    nameLabel.Position = UDim2.new(0, 10, 0, 10)
    nameLabel.BackgroundTransparency = 1
    nameLabel.Text = powerUp.name
    nameLabel.TextColor3 = Color3.fromRGB(255, 255, 255)
    nameLabel.TextScaled = true
    nameLabel.Font = Enum.Font.GothamBold
    nameLabel.TextXAlignment = Enum.TextXAlignment.Left
    nameLabel.Parent = card

    -- Description
    local descLabel = Instance.new("TextLabel")
    descLabel.Size = UDim2.new(1, -20, 0, 25)
    descLabel.Position = UDim2.new(0, 10, 0, 38)
    descLabel.BackgroundTransparency = 1
    descLabel.Text = powerUp.description
    descLabel.TextColor3 = Color3.fromRGB(180, 180, 200)
    descLabel.TextScaled = true
    descLabel.Font = Enum.Font.Gotham
    descLabel.TextXAlignment = Enum.TextXAlignment.Left
    descLabel.Parent = card

    -- Tier buttons row
    local tierFrame = Instance.new("Frame")
    tierFrame.Size = UDim2.new(1, -20, 0, 70)
    tierFrame.Position = UDim2.new(0, 10, 0, 68)
    tierFrame.BackgroundTransparency = 1
    tierFrame.Parent = card

    local tierLayout = Instance.new("UIListLayout")
    tierLayout.FillDirection = Enum.FillDirection.Horizontal
    tierLayout.Padding = UDim.new(0, 5)
    tierLayout.HorizontalAlignment = Enum.HorizontalAlignment.Right
    tierLayout.Parent = tierFrame

    for tierIndex, tier in ipairs(powerUp.tiers) do
        local tierBtn = Instance.new("TextButton")
        tierBtn.Name = "Tier" .. tierIndex
        tierBtn.Size = UDim2.new(0, 75, 0, 60)
        tierBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 90)
        tierBtn.Text = ""
        tierBtn.BorderSizePixel = 0
        tierBtn.Parent = tierFrame

        local tierCorner = Instance.new("UICorner")
        tierCorner.CornerRadius = UDim.new(0, 6)
        tierCorner.Parent = tierBtn

        local tierLabel = Instance.new("TextLabel")
        tierLabel.Size = UDim2.new(1, 0, 0, 25)
        tierLabel.Position = UDim2.new(0, 0, 0, 5)
        tierLabel.BackgroundTransparency = 1
        tierLabel.Text = "T" .. tierIndex
        tierLabel.TextColor3 = Color3.fromRGB(200, 200, 220)
        tierLabel.TextScaled = true
        tierLabel.Font = Enum.Font.GothamBold
        tierLabel.Parent = tierBtn

        local costLabel = Instance.new("TextLabel")
        costLabel.Size = UDim2.new(1, 0, 0, 25)
        costLabel.Position = UDim2.new(0, 0, 0, 30)
        costLabel.BackgroundTransparency = 1
        costLabel.Text = "🪙 " .. tier.cost
        costLabel.TextColor3 = Color3.fromRGB(255, 215, 0)
        costLabel.TextScaled = true
        costLabel.Font = Enum.Font.Gotham
        tierLabel.Parent = tierBtn

        tierBtn.MouseButton1Click:Connect(function()
            purchaseItem(powerUp.id, tierIndex)
        end)

        -- Update button color based on affordability
        if currentCoins < tier.cost then
            tierBtn.BackgroundColor3 = Color3.fromRGB(50, 50, 70)
        end
    end
end

-- Refresh all cards (after purchase or coin update)
local function refreshShop()
    local success, inv = ReplicatedStorage:WaitForChild("RequestInventory"):InvokeServer()
    if success then inventory = inv or {} end

    local success2, coinData = ReplicatedStorage:WaitForChild("RequestCoins"):InvokeServer()
    if success2 and coinData then
        currentCoins = coinData.total
        coinDisplay.Text = "🪙 " .. currentCoins
    end

    -- Rebuild cards
    for _, child in ipairs(scrollFrame:GetChildren()) do
        if child:IsA("Frame") then child:Destroy() end
    end

    for _, powerUp in ipairs(PowerUpCatalog) do
        createPowerUpCard(powerUp)
    end
end

-- Purchase handler
local function purchaseItem(powerUpId, tierIndex)
    local result = ReplicatedStorage:WaitForChild("PurchasePowerUp"):InvokeServer(powerUpId, tierIndex)

    if result.success then
        currentCoins = result.newBalance
        coinDisplay.Text = "🪙 " .. currentCoins

        -- Flash the card green
        for _, child in ipairs(scrollFrame:GetChildren()) do
            if child:IsA("Frame") then
                local nameLabel = child:FindFirstChildWhichIsA("TextLabel")
                -- find by text match
            end
        end

        refreshShop()  -- rebuild with new state
    else
        -- Shake the coin display red
        local tween = TweenService:Create(coinDisplay, TweenInfo.new(0.1), {TextColor3 = Color3.fromRGB(255, 50, 50)})
        tween:Play()
        task.delay(0.3, function()
            coinDisplay.TextColor3 = Color3.fromRGB(255, 215, 0)
        end)
        warn("[ShopUI] Purchase failed: " .. result.reason)
    end
end

-- Open shop button
createShopButton()

-- Also open with 'B' key
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    if input.KeyCode == Enum.KeyCode.B then
        refreshShop()
        screenGui.Enabled = not screenGui.Enabled
    end
end)

print("[ShopUI] Ready")
```

---

## ✅ Session 7 Checklist

- [ ] `PowerUpCatalog` ModuleScript with 6 power-ups × 3 tiers each
- [ ] `ShopService` server script handles purchase transactions
- [ ] Coins deducted on purchase, error if insufficient funds
- [ ] `ShopUI` opens via 🛒 button in HUD or `B` key
- [ ] All 6 power-ups displayed in grid with name, description, tier buttons
- [ ] Tier buttons show cost, grayed out if unaffordable
- [ ] Purchase updates coin display, refreshes UI
- [ ] Attempting to buy unaffordable item shows red flash on coin counter
- [ ] Inventory persists to DataStore

---

## 🧠 Key Concepts Learned

| Concept | What It Does |
|---------|--------------|
| **ModuleScript** | Shared code — `require()` loads it, great for catalogs/configs |
| **UIGridLayout** | Auto-arranges items in a grid — much easier than manual positioning |
| **RemoteFunction InvokeServer** | Client calls server function and waits for return value |
| **:InvokeServer()** return values | Server can return `{success, data}` tuples for clean error handling |
| **UICorner** | Rounded corners on any UI element — makes things look modern |
| **TweenService for UI feedback** | Shake flash on purchase failure — communicates without text |

---

## 🔗 Session 8 Preview

Next session: **Power-Up Effects in Game**  
Apply the purchased power-up effects to actual gameplay — speed boost changes walk speed, double jump enables mid-air jumps, etc.
