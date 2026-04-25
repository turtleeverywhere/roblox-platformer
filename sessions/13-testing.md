# 🐛 Session 13: Testing, Bug Finding & Fixing

**Goal:** Systematically test every feature, find edge cases, and fix the bugs you discover. This is the "real world" part of development.

**Time:** ~90 min  
**Files created:** `sessions/13-testing.md`  
**Prerequisites:** Sessions 1–12 complete

---

## 🧪 Testing Philosophy

**Test in this order:**
1. Happy path (things work when you do everything right)
2. Edge cases (what if X happens at the same time as Y?)
3. Stress tests (what if a player rapidly clicks? what if DataStore fails?)
4. Security (can players cheat? can they break other players' games?)

---

## 🐛 Bug 1 — "Double-Datapoint Collection"

**Problem:** Player touches a coin, it gets collected on both the server (via Touched event) AND the client (via RemoteEvent). Coins are subtracted twice or the server crashes.

**Fix:** The Touched event already handles collection. Remove the RemoteEvent handler for `CoinCollected` on the server since it's only for visual feedback:

```lua
-- In CoinService — REMOVE this (it causes double-collection):
-- ReplicatedStorage.CoinCollected.OnServerEvent:Connect(...)  -- DELETE THIS LINE
```

Instead, keep only the Touched event handler server-side, and have the client listen for `CoinCollected` only for visual effects (not to record the coin).

---

## 🐛 Bug 2 — "Timer Continues After Death"

**Problem:** Player dies → timer keeps ticking → player respawns and immediately dies again because timer ran out during respawn delay.

**Fix in GameManager:**
```lua
local function killPlayer(player)
    local state = getState(player)
    if state ~= GameState.RUNNING then return end

    -- Stop the timer first
    _G.timerService.stop()

    setState(player, GameState.DEAD)

    task.delay(1.5, function()
        local character = player.Character
        if character then
            character:FindFirstChild("Humanoid").Health = 0
        end
        player:LoadCharacter()
        setState(player, GameState.WAITING)
    end)
end
```

And in TimerService:
```lua
_G.timerService = {
    start = function() timerRunning = true end,
    stop = function() timerRunning = false end,
    reset = function()
        timerRunning = false
        timerRemaining = LEVEL_TIME
    end,
    getRemaining = function() return timerRemaining end
}
```

---

## 🐛 Bug 3 — "Coins Lost on Crash"

**Problem:** Player collects 5 coins, server crashes, DataStore save fails — coins are gone.

**Fix:** Save coins incrementally, not just on death/leave:

```lua
-- In CoinService — save on every collection, with retry:
local function addCoins(player, amount)
    local current = loadCoins(player)
    local newTotal = current + amount

    -- Retry logic (DataStore can fail under load)
    local success = false
    for attempt = 1, 3 do
        success = pcall(function()
            coinStore:SetAsync(player.UserId, newTotal)
        end)
        if success then break end
        task.wait(0.5)
    end

    return newTotal
end
```

---

## 🐛 Bug 4 — "Buy While Dead"

**Problem:** Player dies, opens shop during death delay, buys a power-up they can't use because they're dead.

**Fix:** Check game state in `ShopService` purchase handler:

```lua
purchaseEvent.OnServerInvoke = function(player, powerUpId, tierIndex)
    -- Disallow purchases while not in WAITING or RUNNING state
    local state = _G.GameManager and _G.GameManager.getState(player) or "unknown"
    if state ~= "waiting" and state ~= "running" then
        return { success = false, reason = "Cannot shop while " .. state }
    end
    return purchasePowerUp(player, powerUpId, tierIndex)
end
```

---

## 🐛 Bug 5 — "Leaderboard Race Condition"

**Problem:** Two players finish at the exact same time → DataStore read/write race → one time gets lost.

**Fix:** Use `IncrementAsync` for atomic updates, or wrap in a `pcall` with retry:

```lua
-- Atomic increment for best time
local function atomicRecordTime(playerName, time)
    local success, data = pcall(function()
        local leaderboard = leaderboardStore:GetAsync("global") or {}
        table.insert(leaderboard, {name = playerName, time = time})
        table.sort(leaderboard, function(a, b) return a.time < b.time end)
        while #leaderboard > TOP_N do table.remove(leaderboard) end
        leaderboardStore:SetAsync("global", leaderboard)
        return leaderboard
    end)
    return success and data or {}
end
```

---

## 🧪 Step 2 — Edge Case Test Matrix

Test these specific scenarios:

| Test | Action | Expected | Pass? |
|------|--------|----------|-------|
| Coin overlap | Jump through 3 coins rapidly | All 3 collected, correct count | |
| Touch start during countdown | Step on start while countdown active | Nothing happens (ignored) | |
| Jump during countdown | Press Space during countdown | Jumping works (player is free to move before GO) | |
| Fall into pit during countdown | Fall into death zone while countdown active | Dies, respawns, countdown resets | |
| Power-up expires at death | Shield expires while dead | Effect removed cleanly | |
| Shop while paused | Press B (shop) while paused | Shop opens (override pause) | |
| Rapid coin touch | Stand in a coin field, don't move | All coins collected, no duplicates | |
| Rejoin after crash | Crash and rejoin | Coins restored from DataStore | |
| Buy max tier with insufficient coins | Try to buy Tier 3 when only afford Tier 1 | Error shown, no purchase | |
| Load game with no DataStore | Fresh player, no data yet | No crash, defaults to 0 coins | |

---

## ⚡ Step 3 — Stress Test

Write a simple stress test script that simulates 100 rapid events:

```lua
-- StressTest.lua (LocalScript — temporary, delete after)
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

local player = Players.LocalPlayer
local clicks = 0
local startTime = tick()

for i = 1, 100 do
    task.spawn(function()
        local result = ReplicatedStorage:WaitForChild("PurchasePowerUp"):InvokeServer("speed_boost", 1)
        clicks = clicks + 1
    end)
end

print("100 rapid purchases attempted in " .. (tick() - startTime) .. "s")
print("Processed: " .. clicks)
```

---

## ✅ Session 13 Checklist

- [ ] Double-collection bug fixed (server-side Touched only)
- [ ] Timer stops on death, doesn't kill player on respawn
- [ ] DataStore saves with retry logic (3 attempts)
- [ ] Cannot purchase while dead/finished
- [ ] Leaderboard race condition handled
- [ ] All 10 edge cases tested and passing
- [ ] Stress test completed (100 rapid events, no crash)
- [ ] No script errors in Output window

---

## 🧠 Key Concepts Learned

| Concept | What It Does |
|---------|--------------|
| **pcall + retry loop** | Resilient DataStore saves under load |
| **Race condition** | Two events racing to read/write the same data → data loss |
| **Atomic updates** | Using `IncrementAsync` or pcall-protected read-modify-write |
| **Edge case testing** | Finding bugs that only appear in specific timing situations |
| **State guards** | Checking state before allowing actions (no shop while dead) |

---

## 🔗 Session 14 Preview

Next session: **Publishing & Community**  
Prepare for Roblox publishing — thumbnails, descriptions, testing permissions, and how to share your game with others.
