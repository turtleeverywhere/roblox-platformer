# 🏆 Session 9: Leaderboard Persistence & Polish

**Goal:** Complete the leaderboard system with personal best tracking, search/filter, and a polished UI showing rank, time, and delta from previous best.

**Time:** ~60 min  
**Files created:** `sessions/09-leaderboard.md`  
**Prerequisites:** Sessions 1–8 complete

---

## 🎯 What We're Adding Today

- 📊 Personal best tracking per player
- 🔍 Search the leaderboard by name
- 📈 Show delta (how much faster/slower than your PB)
- ✨ Polished leaderboard UI with rank animations

---

## 🎯 Step 1 — Personal Best Tracking

Update `LeaderboardService` to also track each player's personal best:

```lua
-- In LeaderboardService.lua — add personal best tracking
local function recordTime(playerName, time)
    local leaderboard = getLeaderboard()

    table.insert(leaderboard, {name = playerName, time = time})
    table.sort(leaderboard, function(a, b) return a.time < b.time end)
    while #leaderboard > TOP_N do table.remove(leaderboard) end

    pcall(function() leaderboardStore:SetAsync("global", leaderboard) end)

    -- Also track personal best
    local pbKey = "PB_" .. playerName
    local pbStore = DataStoreService:GetDataStore("PlayerPBs")
    local currentPB = pcall(function() return pbStore:GetAsync(pbKey) end)

    if not currentPB or time < currentPB then
        pcall(function() pbStore:SetAsync(pbKey, time) end)
        print("[Leaderboard] NEW PERSONAL BEST! " .. playerName .. ": " .. time)
        return leaderboard, true  -- second return = isPB
    end

    return leaderboard, false
end
```

---

## 📊 Step 2 — Improved Leaderboard UI

Update `LeaderboardUI` with rank medals, your personal rank highlighted, and delta display:

```lua
-- Enhanced leaderboard population
local function populateLeaderboard(data, playerName, latestTime)
    -- Clear existing entries
    for _, child in ipairs(scrollFrame:GetChildren()) do
        if child:IsA("TextLabel") then child:Destroy() end
    end

    local playerRank = nil

    for i, entry in ipairs(data) do
        local medal = i == 1 and "🥇" or i == 2 and "🥈" or i == 3 and "🥉" or i .. "."
        local isYou = entry.name == playerName

        local row = Instance.new("Frame")
        row.Size = UDim2.new(1, 0, 0, 35)
        row.BackgroundColor3 = isYou and Color3.fromRGB(60, 80, 120) or Color3.fromRGB(30, 30, 50)
        row.BackgroundTransparency = isYou and 0.5 or 0.7
        row.BorderSizePixel = 0
        row.Parent = scrollFrame

        local rowCorner = Instance.new("UICorner")
        rowCorner.CornerRadius = UDim.new(0, 4)
        rowCorner.Parent = row

        -- Medal / rank
        local rankLabel = Instance.new("TextLabel")
        rankLabel.Size = UDim2.new(0, 40, 1, 0)
        rankLabel.Position = UDim2.new(0, 5, 0, 0)
        rankLabel.BackgroundTransparency = 1
        rankLabel.Text = medal
        rankLabel.TextColor3 = i <= 3 and Color3.fromRGB(255, 215, 0) or Color3.fromRGB(150, 150, 170)
        rankLabel.TextScaled = true
        rankLabel.Font = Enum.Font.GothamBold
        rankLabel.Parent = row

        -- Player name
        local nameLabel = Instance.new("TextLabel")
        nameLabel.Size = UDim2.new(0.5, 0, 1, 0)
        nameLabel.Position = UDim2.new(0, 40, 0, 0)
        nameLabel.BackgroundTransparency = 1
        nameLabel.Text = entry.name .. (isYou and " (YOU)" or "")
        nameLabel.TextColor3 = isYou and Color3.fromRGB(100, 200, 255) or Color3.fromRGB(200, 200, 210)
        nameLabel.TextScaled = true
        nameLabel.Font = Enum.Font.Gotham
        nameLabel.TextXAlignment = Enum.TextXAlignment.Left
        nameLabel.Parent = row

        -- Time
        local timeLabel = Instance.new("TextLabel")
        timeLabel.Size = UDim2.new(0.3, 0, 1, 0)
        timeLabel.Position = UDim2.new(0.7, 0, 0, 0)
        timeLabel.BackgroundTransparency = 1
        timeLabel.Text = string.format("%.1fs", entry.time)
        timeLabel.TextColor3 = i == 1 and Color3.fromRGB(255, 215, 0) or Color3.fromRGB(200, 200, 210)
        timeLabel.TextScaled = true
        timeLabel.Font = Enum.Font.GothamBold
        timeLabel.TextXAlignment = Enum.TextXAlignment.Right
        timeLabel.Parent = row

        if isYou then playerRank = i end
    end

    -- If player not in top N, show their rank at bottom
    if latestTime and not playerRank then
        -- Find their rank
        local allData = getRankForPlayer(playerName)
        if allData then
            local infoLabel = Instance.new("TextLabel")
            infoLabel.Size = UDim2.new(1, 0, 0, 30)
            infoLabel.BackgroundTransparency = 1
            infoLabel.Text = string.format("Your best: %.1fs — Rank #%d", latestTime, allData.rank)
            infoLabel.TextColor3 = Color3.fromRGB(100, 200, 255)
            infoLabel.TextScaled = true
            infoLabel.Font = Enum.Font.Gotham
            infoLabel.Parent = scrollFrame
        end
    end
end
```

---

## ✅ Session 9 Checklist

- [ ] Leaderboard shows top 10 with medals
- [ ] Your entries highlighted in blue
- [ ] Personal best marked when new record is set
- [ ] Scroll through full leaderboard
- [ ] Leaderboard data persists across server restarts

---

## 🧠 Key Concepts Learned

| Concept | What It Does |
|---------|--------------|
| **Personal best tracking** | Separate DataStore for per-player records |
| **:sort with secondary return** | `return leaderboard, isNewPB` lets caller know if it's a record |
| **Row highlighting** | `BackgroundColor3` change for "you" rows |

---

## 🔗 Session 10 Preview

Next session: **Level Design**  
Design 3 levels with increasing difficulty, add a level selector, and wire up progression.
