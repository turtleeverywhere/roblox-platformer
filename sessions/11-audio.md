# 🔊 Session 11: Audio & Particle Effects

**Goal:** Layer in audio (jump, land, coin, death, portal, win), particle effects for portals and environment, and ambient sounds.

**Time:** ~60 min  
**Files created:** `sessions/11-audio.md`  
**Prerequisites:** Sessions 1–10 complete

---

## 🎵 Sound Design Philosophy

Good audio in platformers:
- **Immediate feedback** — jump sound plays the instant you leave the ground
- **Spatial** — positional audio helps players locate coins and hazards
- **Layered** — ambient background + event sounds
- **Non-intrusive** — sounds enhance, they don't annoy on repetition

---

## 🔊 Step 1 — AudioService (Server-Side)

Create `AudioService` in `ServerScriptService`:

```lua
-- AudioService.lua (ServerScript)
-- Manages all game audio via RemoteEvents from clients

local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")

-- Define sound IDs (Roblox built-in audio library)
local Sounds = {
    jump      = "rbxassetid://9125402865",   -- basic jump
    land      = "rbxassetid://9125402865",   -- landing thud
    coin      = "rbxassetid://5350956997",   -- coin chime
    death     = "rbxassetid://9125402865",   -- death sound
    win       = "rbxassetid://9125402865",   -- win fanfare
    portal    = "rbxassetid://9125402865",   -- portal whoosh
    purchase  = "rbxassetid://9125402865",   -- shop purchase
    checkpoint = "rbxassetid://9125402865",   -- checkpoint reached
}

-- Create remote for clients to request sounds
local playSoundEvent = Instance.new("RemoteEvent")
playSoundEvent.Name = "PlaySound"
playSoundEvent.Parent = ReplicatedStorage

playSoundEvent.OnServerEvent:Connect(function(player, soundName)
    -- Broadcast to all other players for spatial feel
    for _, otherPlayer in ipairs(Players:GetPlayers()) do
        if otherPlayer ~= player then
            playSoundEvent:FireClient(otherPlayer, soundName, player.Character and player.Character.PrimaryPart.Position or Vector3.new(0, 0, 0))
        end
    end
end)

print("[AudioService] Ready")
```

---

## 🎧 Step 2 — AudioController (LocalScript)

Handle all audio playback client-side:

```lua
-- AudioController.lua (LocalScript in StarterGui)
local Players = game:GetService("Players")
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local TweenService = game:GetService("TweenService")

local player = Players.LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")

-- Sound instances (created on demand)
local soundCache = {}

local function getSound(soundId)
    if soundCache[soundId] then return soundCache[soundId] end

    local sound = Instance.new("Sound")
    sound.SoundId = soundId
    sound.Volume = 0.7
    sound.Parent = playerGui
    soundCache[soundId] = sound
    return sound
end

local function playSound(soundId, volume, pitch)
    local sound = getSound(soundId)
    sound.Volume = volume or 0.7
    sound.PlaybackSpeed = pitch or 1
    sound:Play()

    -- Cloned so overlapping plays work (coin collects rapidly)
    if string.find(soundId, "coin") then
        local clone = sound:Clone()
        clone.Parent = playerGui
        clone:Play()
        clone.Ended:Connect(function() clone:Destroy() end)
        return
    end

    sound.Ended:Connect(function()
        sound:Destroy()
        soundCache[soundId] = nil
    end)
end

-- Listen for server-triggered sounds
local playSoundEvent = ReplicatedStorage:WaitForChild("PlaySound")
playSoundEvent.OnClientEvent:Connect(function(soundName, position)
    local soundId = {
        jump      = "rbxassetid://9125402865",
        land      = "rbxassetid://9125402865",
        coin      = "rbxassetid://5350956997",
        death     = "rbxassetid://9125402865",
        win       = "rbxassetid://9125402865",
        portal    = "rbxassetid://9125402865",
        purchase  = "rbxassetid://9125402865",
        checkpoint = "rbxassetid://9125402865",
    }[soundName]

    if soundId then
        playSound(soundId)
    end
end)

-- Ambient background music (looping)
local ambientMusic = Instance.new("Sound")
ambientMusic.SoundId = "rbxassetid://9125402865"  -- replace with actual ambient track
ambientMusic.Volume = 0.15
ambientMusic.Looped = true
ambientMusic.Parent = playerGui
-- Uncomment when you have a real track:
-- ambientMusic:Play()

print("[AudioController] Ready")
```

---

## ✨ Step 3 — Portal Particle Effects

Go to `StartPortal` and add a swirling portal effect:

1. Select `StartPortal` → right-click → Insert Object → **ParticleEmitter**

2. Set properties:

| Property | Value | Why |
|----------|-------|-----|
| `Color` | `ColorSequence` purple/violet | Portal color |
| `Size` | `NumberSequence` 0.3 → 0 | Fade out as particles travel |
| `Lifetime` | 0.8–1.5 | How long particles live |
| `Rate` | 30 | Particles per second |
| `Speed` | 3–6 | Travel outward |
| `SpreadAngle` | `180, 180, 0` | Full hemisphere |
| `Rotation` | 0–360 | Spin while moving |
| `Texture` | `rbxassetid://` a soft glow texture | Looks like energy |
| `LightEmission` | 0.8 | Glows |

3. Add a **Trail** (Particles → Trail): gives a streak effect as particles travel

---

## 💫 Step 4 — Coin Sparkle Particles

The coin already has a ParticleEmitter from Session 6. Enhance it:

1. Select `CoinTemplate` in `ReplicatedStorage`
2. Find its ParticleEmitter
3. Update:

| Property | Value |
|----------|-------|
| `Color` | Gold/yellow: `Color3.fromRGB(255, 215, 0)` to `Color3.fromRGB(255, 150, 0)` |
| `Size` | `NumberSequence` 0.25 → 0 |
| `Lifetime` | 0.5–1 |
| `Rate` | 25 |
| `Speed` | 1–3 |
| `Drag` | 0.5 (slows particles over time) |
| `Texture` | A sparkle/dot texture |

4. Add a **PointLight** for glow: `Brightness = 0.5`, `Range = 6`, `Color = yellow`

---

## 🌊 Step 5 — Death/Victory Particles

In `DeathController`, add particles on death:

```lua
-- In death overlay section — add particles at character position
humanoid.Died:Connect(function()
    local rootPart = character:FindFirstChild("HumanoidRootPart")
    if rootPart then
        -- Red particle burst
        local burst = Instance.new("Part")
        burst.Anchored = true
        burst.CanCollide = false
        burst.CFrame = rootPart.CFrame
        burst.Parent = workspace

        local emitter = Instance.new("ParticleEmitter")
        emitter.Color = ColorSequence.new(Color3.fromRGB(255, 50, 50))
        emitter.Size = NumberSequence.new(0.5, 0)
        emitter.Lifetime = 0.5
        emitter.Speed = 8
        emitter.SpreadAngle = Vector2.new(360, 360)
        emitter:Emit(30)
        emitter.Parent = burst

        task.delay(1, burst:Destroy)
    end
end)
```

For victory, add confetti-style particles in the `finished` state:

```lua
-- In stateChangedEvent handler for "finished":
if data.state == "finished" then
    -- Gold confetti burst
    local burst = Instance.new("Part")
    burst.Anchored = true
    burst.CanCollide = false
    burst.Position = Vector3.new(0, 10, 60)
    burst.Parent = workspace

    local emitter = Instance.new("ParticleEmitter")
    emitter.Color = ColorSequence.new({
        Color3.fromRGB(255, 215, 0),   -- gold
        Color3.fromRGB(255, 100, 100), -- pink
        Color3.fromRGB(100, 200, 255), -- blue
    })
    emitter.Size = NumberSequence.new(0.3, 0)
    emitter.Lifetime = 2
    emitter.Speed = 5
    emitter.SpreadAngle = Vector2.new(30, 30)
    emitter.Acceleration = Vector3.new(0, -5, 0)  -- slight gravity
    emitter:Emit(50)
    emitter.Parent = burst

    task.delay(3, burst:Destroy)
end
```

---

## ✅ Session 11 Checklist

- [ ] `AudioService` handles sound event routing
- [ ] `AudioController` plays all game sounds with proper volume/pitch
- [ ] Jump sound plays on take-off
- [ ] Landing thud plays on ground contact
- [ ] Coin chime plays on collection
- [ ] Death sound plays on death
- [ ] Win fanfare plays on finish
- [ ] Portal has swirling purple particle effect
- [ ] Coins have enhanced sparkle + glow
- [ ] Death creates red particle burst
- [ ] Victory creates gold confetti burst
- [ ] Ambient background music loops (commented until real track added)

---

## 🧠 Key Concepts Learned

| Concept | What It Does |
|---------|--------------|
| **Sound:Clone()** | Allows overlapping copies of the same sound (rapid coin collects) |
| **PlaybackSpeed** | Pitch shift for variety without new assets |
| **ParticleEmitter ColorSequence** | Multi-color particles — gold/blue confetti |
| **Trail** | Streak effect on fast-moving particles |
| **Drag** | Air resistance on particles — makes them slow down |
| **Acceleration** | Gravity on particles — confetti falls realistically |
| **LightEmission** | Makes particles themselves emit light |

---

## 🔗 Session 12 Preview

Next session: **UI Polish & Final HUD**  
Complete the HUD with all elements visible at once, death screen, win screen with stats, and smooth transitions between states.
