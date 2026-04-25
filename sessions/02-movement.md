# 🏃 Session 2: Custom Movement & Jumping

**Goal:** Replace the default Roblox character with your own custom movement script. Full control over speed, jump force, and feel.

**Time:** ~60–90 min  
**Files created:** `sessions/02-movement.md`  
**Prerequisites:** Session 1 complete

---

## 🤔 Why Custom Movement?

The default Roblox character is great for shooters and third-person adventures. But for a precision platformer, you need:
- **Variable jump height** (hold jump longer = jump higher)
- **Tunable gravity** (floatier or heavier feel)
- **Coyote time** (can jump briefly after walking off a ledge)
- **Wall sliding / wall jumping**
- **Responsive air control** (steer mid-air)

All of that requires writing your own physics.

---

## 📦 Step 1 — Create the Player Script

We'll use a **LocalScript** inside `StarterCharacterScripts`. This runs on each player's client.

1. Right-click `StarterCharacterScripts` → Insert Object → LocalScript
2. Name it `PlayerController`
3. Delete any existing scripts there if you have the default `Animate` script — it fights with our custom movement

---

## 🎮 Step 2 — Core Movement Script

Paste this into `PlayerController`:

```lua
-- PlayerController.lua (LocalScript)
-- Full custom movement with tunable physics

local Players = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")

local player = Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoid = character:WaitForChild("Humanoid")
local rootPart = character:WaitForChild("HumanoidRootPart")

-- 🔧 Tunable Parameters — adjust these to change feel
local WALK_SPEED = 16          -- studs/sec (default is 16)
local JUMP_FORCE = 50         -- impulse strength (default is 50)
local GRAVITY = 196.2          -- studs/sec² (Earth gravity = 196.2, moon = 32)
local AIR_CONTROL = 0.6        -- 0-1, how much you can steer mid-air (0 = none, 1 = full)
local MOUSE_SENSITIVITY = 0.002

-- Internal state
local currentVelocity = rootPart.AssemblyLinearVelocity
local isGrounded = false
local jumpPressed = false
local jumpHeld = false
local jumpHoldTime = 0
local MAX_JUMP_HOLD_TIME = 0.2  -- seconds — hold up to this for full jump

-- Input tracking
local moveDirection = Vector3.new(0, 0, 0)
local inputX = 0
local inputZ = 0

-- Directional input
UserInputService.InputBegan:Connect(function(input, gameProcessed)
    if gameProcessed then return end
    if input.KeyCode == Enum.KeyCode.W or input.KeyCode == Enum.KeyCode.Up then
        inputZ = -1
    elseif input.KeyCode == Enum.KeyCode.S or input.KeyCode == Enum.KeyCode.Down then
        inputZ = 1
    elseif input.KeyCode == Enum.KeyCode.A or input.KeyCode == Enum.KeyCode.Left then
        inputX = -1
    elseif input.KeyCode == Enum.KeyCode.D or input.KeyCode == Enum.KeyCode.Right then
        inputX = 1
    elseif input.KeyCode == Enum.KeyCode.Space then
        jumpPressed = true
        jumpHeld = true
    end
end)

UserInputService.InputEnded:Connect(function(input, gameProcessed)
    if input.KeyCode == Enum.KeyCode.W or input.KeyCode == Enum.KeyCode.Up then
        if inputZ == -1 then inputZ = 0 end
    elseif input.KeyCode == Enum.KeyCode.S or input.KeyCode == Enum.KeyCode.Down then
        if inputZ == 1 then inputZ = 0 end
    elseif input.KeyCode == Enum.KeyCode.A or input.KeyCode == Enum.KeyCode.Left then
        if inputX == -1 then inputX = 0 end
    elseif input.KeyCode == Enum.KeyCode.D or input.KeyCode == Enum.KeyCode.Right then
        if inputX == 1 then inputX = 0 end
    elseif input.KeyCode == Enum.KeyCode.Space then
        jumpHeld = false
    end
end)

-- Physics update (runs every frame)
RunService.Heartbeat:Connect(function(deltaTime)
    if not humanoid or not rootPart then return end
    if humanoid.Health <= 0 then return end

    currentVelocity = rootPart.AssemblyLinearVelocity

    -- Ground check: raycast downward from root
    local rayOrigin = rootPart.Position
    local rayDir = Vector3.new(0, -3.2, 0)  -- 3.2 studs down (character height / 2)
    local rayParams = RaycastParams.new()
    rayParams.FilterDescendantsInstances = {character}
    rayParams.FilterType = Enum.RaycastFilterType.Exclude

    local result = workspace:Raycast(rayOrigin, rayDir, rayParams)
    isGrounded = (result ~= nil)

    -- Move direction relative to camera facing
    local camera = workspace.CurrentCamera
    local camCFrame = camera.CFrame
    local forward = Vector3.new(camCFrame.LookVector.X, 0, camCFrame.LookVector.Z).Unit
    local right = Vector3.new(camCFrame.RightVector.X, 0, camCFrame.RightVector.Z).Unit

    local wishDir = (forward * inputZ + right * inputX)
    if wishDir.Magnitude > 0 then
        wishDir = wishDir.Unit
    end

    -- Build movement velocity
    local moveVel = wishDir * WALK_SPEED

    -- Blend with current velocity for air control
    if not isGrounded then
        moveVel = currentVelocity * (1 - AIR_CONTROL) + wishDir * WALK_SPEED * AIR_CONTROL
    end

    -- Apply horizontal velocity
    rootPart.AssemblyLinearVelocity = Vector3.new(moveVel.X, currentVelocity.Y, moveVel.Z)

    -- Jumping
    if jumpPressed and isGrounded then
        rootPart.AssemblyLinearVelocity = Vector3.new(
            currentVelocity.X,
            JUMP_FORCE,
            currentVelocity.Z
        )
        isGrounded = false
    end
    jumpPressed = false

    -- Variable jump height: cut velocity if jump released early
    if jumpHeld == false and currentVelocity.Y > 0 then
        rootPart.AssemblyLinearVelocity = Vector3.new(
            currentVelocity.X,
            currentVelocity.Y * 0.5,  -- cut upward velocity in half
            currentVelocity.Z
        )
    end

    -- Gravity (override physics for tuned feel)
    if not isGrounded then
        rootPart.AssemblyLinearVelocity = Vector3.new(
            rootPart.AssemblyLinearVelocity.X,
            currentVelocity.Y - GRAVITY * deltaTime,
            rootPart.AssemblyLinearVelocity.Z
        )
    end
end)

-- Character death / respawn handling
humanoid.Died:Connect(function()
    print("Player died!")
end)
```

---

## 🔧 Tuning Guide

These are the numbers that make your platformer *feel* distinct:

| Parameter | Low Value (0.3x) | Default | High Value (2x) | Effect |
|-----------|------------------|---------|-----------------|--------|
| `WALK_SPEED` | 5 studs/s (sluggish) | 16 | 32 studs/s (fast) | How fast you move |
| `JUMP_FORCE` | 25 (tiny hop) | 50 | 80 (super jump) | How high you go |
| `GRAVITY` | 98 (moon) | 196.2 | 392 (heavy) | Floatiness vs weight |
| `AIR_CONTROL` | 0 (gliding) | 0.6 | 1 (full control) | Mid-air steering |
| `MAX_JUMP_HOLD_TIME` | 0.05s | 0.2s | 0.4s | Hold-to-jump-higher |

**Tip:** Start with defaults. Get the game working first, then tune. The difference between a "good" platformer and a "great" one is often just tuning numbers.

---

## 🚀 Step 3 — Coyote Time (Nice-to-Have)

**Coyote time** = you can still jump for ~100ms after walking off a ledge. It makes platforming feel more forgiving.

Add this variable near the top of your script:

```lua
local COYOTE_TIME = 0.1  -- seconds of grace period after leaving ground
local coyoteTimer = 0
local wasGrounded = false
```

Then modify the jump logic in Heartbeat:

```lua
-- Track coyote time
if isGrounded then
    coyoteTimer = COYOTE_TIME
    wasGrounded = true
elseif wasGrounded and coyoteTimer > 0 then
    coyoteTimer = coyoteTimer - deltaTime
end

-- Ground check for jumping (includes coyote time)
local canJump = isGrounded or (coyoteTimer > 0)

if jumpPressed and canJump then
    rootPart.AssemblyLinearVelocity = Vector3.new(
        currentVelocity.X,
        JUMP_FORCE,
        currentVelocity.Z
    )
    isGrounded = false
    coyoteTimer = 0
    wasGrounded = false
end
```

---

## 🧪 Step 4 — Jump Pad (Fun Power-Up)

Add a simple jump pad in the workspace to test your tuning:

1. Create a Part named `JumpPad`, size `8, 0.5, 8`, position between platforms
2. Material: `Neon`, BrickColor: `Bright red`
3. Add a **Script** inside it:

```lua
-- JumpPad: launches player into the air when touched
local pad = script.Parent
local BOOST_FORCE = 80  -- how hard it launches

pad.Touched:Connect(function(hit)
    local humanoid = hit.Parent:FindFirstChild("Humanoid")
    if humanoid then
        -- Apply upward boost
        local vel = hit.Parent.PrimaryPart.AssemblyLinearVelocity
        hit.Parent.PrimaryPart.AssemblyLinearVelocity = Vector3.new(vel.X, BOOST_FORCE, vel.Z)
    end
end)
```

---

## 📐 Step 5 — Align Movement to Camera

Right now, WASD is relative to the **camera** facing (forward = where you're looking). That's good. But what if you want **fixed-axis** movement (W always = world +Z) for a retro platformer feel?

Replace the wishDir calculation with:

```lua
-- Fixed-axis (classic platformer — no camera dependency)
local wishDir = Vector3.new(inputX, 0, inputZ)
```

Or add a **camera-relative** option:

```lua
local USE_CAMERA_RELATIVE = true  -- flip this to change

local wishDir
if USE_CAMERA_RELATIVE then
    local camera = workspace.CurrentCamera
    local camCFrame = camera.CFrame
    local forward = Vector3.new(camCFrame.LookVector.X, 0, camCFrame.LookVector.Z).Unit
    local right = Vector3.new(camCFrame.RightVector.X, 0, camCFrame.RightVector.Z).Unit
    wishDir = (forward * inputZ + right * inputX)
else
    wishDir = Vector3.new(inputX, 0, inputZ)
end
```

---

## ✅ Session 2 Checklist

- [ ] `PlayerController` LocalScript created in StarterCharacterScripts
- [ ] WASD/Arrow movement working (relative to camera)
- [ ] Space bar jumping works
- [ ] Variable jump height (tap vs hold) working
- [ ] Gravity tuned (not floaty, not heavy)
- [ ] Coyote time added (0.1s grace period)
- [ ] Jump pad tested and boosting player
- [ ] Air control adjustable via `AIR_CONTROL` parameter

---

## 🧠 Key Concepts Learned

| Concept | What It Does |
|---------|--------------|
| **Heartbeat** | Runs every frame (~60fps) — good for physics updates |
| **Raycast** | Shoots a ray downward to detect if we're on ground |
| **AssemblyLinearVelocity** | Directly sets character velocity — bypasses Roblox's built-in character physics |
| **Variable jump** | Cut upward velocity on key release for shorter hops |
| **Coyote time** | Grace period after leaving ground — makes jumps feel fair |
| **AIR_CONTROL** | Blend between air speed and ground speed for mid-air steering |

---

## 🔗 Session 3 Preview

Next session: **Checkpoints & Portals**  
You'll add a state machine (waiting → running → finished → dead), checkpoint zones that save progress, and start/finish portal triggers that drive the game flow.
