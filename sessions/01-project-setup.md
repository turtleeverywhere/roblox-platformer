# 🎮 Session 1: Project Setup & First Platform

**Goal:** Open Roblox Studio, create a Baseplate project, build the spawn area, understand the workspace hierarchy.

**Time:** ~45–60 min  
**Files created:** `sessions/01-project-setup.md`

---

## 🗺️ What You're Building Today

By the end of this session you'll have:
- A new Roblox Studio project from the Baseplate template
- A spawn platform with a start portal
- A finish platform with a goal area
- Basic platforming gap between them
- Understanding of how the Explorer panel maps to the game hierarchy

---

## 📦 Step 1 — Create the Project

1. Open **Roblox Studio** (download from roblox.com if you don't have it)
2. Click **New** → choose **Baseplate** template
3. Save the place: `File → Save to OneDrive` (or local), name it `PlatformerDemo`

> **Why Baseplate?** It gives you a pre-made spawn, sky, lighting — a clean starting point instead of a blank void.

---

## 🏗️ Step 2 — Understand the Explorer

Open the **Explorer** panel (View → Explorer if hidden). You'll see:

```
Game
├── Workspace          ← All physical parts live here
│   ├── Camera
│   ├── Lighting
│   └── Baseplate      ← The floor (we'll modify this)
├── Players            ← Per-player data (Backpack, PlayerGui, etc.)
├── Lighting           ← Ambient lighting settings
├── ReplicatedStorage  ← Shared assets (client + server can read)
├── ServerScriptService ← Server-only scripts
├── StarterPlayer
│   ├── StarterPlayerScripts   ← LocalScripts run here
│   └── StarterCharacterScripts ← Character scripts
└── StarterGui         ← UI that appears for all players
```

**Key mental model:** `Workspace` = the 3D world. `ServerScriptService` = server code. `StarterGui` = UI.

---

## 🪨 Step 3 — Build the Spawn Platform

1. In the **Explorer**, click on **Baseplate** → press **Delete** (we'll replace it)
2. Click **Model** in the top toolbar → search for **Part**
3. A new Part appears in your workspace — rename it to `SpawnPlatform`
4. Set its properties in the **Properties** panel:

| Property | Value | Why |
|----------|-------|-----|
| `Size` | `16, 1, 16` | 16×1×16 studs — big enough to stand on |
| `Position` | `0, 0.5, 0` | Sits at y=0.5 so it sits on the ground plane |
| `Anchored` | `true` | Parts don't fall unless anchored |
| `BrickColor` | `Bright green` | Visual distinction |
| `Material` | `Grass` | Looks like ground |
| `Name` | `SpawnPlatform` | Rename in Explorer |

5. In the top toolbar, click **Model → Surface → Spawn Location** — this marks it as the player spawn point. Roblox automatically sets `SpawnLocation` properties.

---

## 🚪 Step 4 — Create the Start Portal

A portal announces "this is where the run starts." We'll make a glowing block.

1. **Insert → Part** → rename to `StartPortal`
2. Set properties:

| Property | Value |
|----------|-------|
| `Size` | `4, 7, 1` |
| `Position` | `0, 4.5, 0` (centered on SpawnPlatform, 4.5 studs up — halfway up) |
| `Anchored` | `true` |
| `BrickColor` | `Bright violet` |
| `Transparency` | `0.3` (semi-transparent) |
| `Material` | `Neon` |

3. Add a **SurfaceGui** so we can put text on it:
   - Right-click `StartPortal` → Insert Object → **SurfaceGui**
   - Inside `SurfaceGui` → Insert Object → **TextLabel**
   - Set the TextLabel properties:

| Property | Value |
|----------|-------|
| `Size` | `1, 0, 1, 0` (fills the whole surface) |
| `Text` | `START` |
| `TextColor3` | `255, 255, 255` (white) |
| `TextScaled` | `true` |
| `Font` | `GothamBold` |

4. Reposition the TextLabel on the front face:
   - Select the `SurfaceGui` → in Properties set `Face` to `Front`

---

## 🏁 Step 5 — Create the Finish Area

Now build the goal platform on the other side of a gap.

1. **Insert → Part** → rename to `FinishPlatform`
2. Set properties:

| Property | Value |
|----------|-------|
| `Size` | `16, 1, 16` |
| `Position` | `0, 0.5, 60` (60 studs away — a good gap to jump) |
| `Anchored` | `true` |
| `BrickColor` | `Bright orange` |
| `Material` | `Concrete` |

3. Add a finish portal: insert a new Part → `FinishPortal`
   - Size `4, 7, 1`, Position `0, 4.5, 60`, BrickColor `Bright blue`, Material `Neon`, Transparency `0.3`
   - Add SurfaceGui + TextLabel, text `FINISH`, Face `Front`

---

## 🎯 Step 6 — Build Some Platforms (The Obstacle Path)

Between start and finish, create a path of platforms the player must jump across.

1. Create a series of platforms between Z=0 and Z=60
2. Suggested positions (part sizes all `6, 1, 6`):

| Part Name | Position | BrickColor |
|-----------|----------|------------|
| `Platform1` | `0, 2, 15` | `Dark green` |
| `Platform2` | `5, 3, 22` | `Navy blue` |
| `Platform3` | `0, 3.5, 30` | `Dark green` |
| `Platform4` | `-5, 4, 38` | `Navy blue` |
| `Platform5` | `0, 4.5, 46` | `Dark green` |

All `Anchored = true`, `Material = Concrete`.

3. For variety, make one platform move:
   - Select `Platform3` → add a **Script** (right-click → Insert Object → Script)
   - Paste this code:

```lua
-- Platform3: moves back and forth along Z axis
local platform = script.Parent
local TweenService = game:GetService("TweenService")

local originalPos = platform.Position  -- Remember where we start
local tweenInfo = TweenInfo.new(
    2,                    -- 2 seconds per move
    Enum.EasingStyle.Linear,
    Enum.EasingDirection.Out,
    -1,                   -- loop forever (-1 = infinite)
    true                  -- reverse direction on each iteration (ping-pong)
)

local goal = {}
goal.Position = originalPos + Vector3.new(0, 0, 8)

local tween = TweenService:Create(platform, tweenInfo, goal)
tween:Play()
```

> **What this does:** `TweenService` animates the platform's position smoothly. The `-1` + `true` combo makes it ping-pong forever. When the player stands on it, they get carried along (since the platform is Anchored, physics doesn't apply — but we'll fix that later with a body mover).

---

## 🧭 Step 7 — Add a Camera Lock (Better for Platformers)

By default, Roblox uses a floating camera. Platformers feel better with a locked, side-view camera.

1. In **StarterPlayer → StarterCharacterScripts**, right-click → Insert Object → **LocalScript**
2. Name it `CameraLock`
3. Paste:

```lua
-- Lock camera to a side-scrolling view
local camera = workspace.CurrentCamera
local player = game.Players.LocalPlayer

-- Wait for character to load
local character = player.Character or player.CharacterAdded:Wait()

camera.CameraType = Enum.CameraType.Custom
camera.CameraSubject = character:WaitForChild("Humanoid")

-- Set a fixed offset behind and above the character
local offset = Instance.new("BodyPosition")
offset.Position = Vector3.new(0, 5, 12)  -- behind and above
offset.Parent = camera
```

> **Note:** Roblox's default camera works OK for now — this is a "nice to have." If the game feels weird, skip this step and come back.

---

## 🏠 Step 8 — Lighting & Atmosphere

1. Select `Lighting` in the Explorer
2. Set `OutdoorAmbient` to a nice blue: `Color3.fromRGB(150, 180, 200)`
3. Set `Brightness` to `2`
4. Set `TimeOfDay` to `"14:00"` (midday — good visibility)
5. Right-click Lighting → Insert Object → **Sky** for a proper sky

---

## ✅ Session 1 Checklist

Mark each done:
- [ ] Baseplate project created and saved
- [ ] SpawnPlatform at (0, 0.5, 0) — green grass
- [ ] StartPortal (violet neon) at (0, 4.5, 0) with "START" text
- [ ] FinishPlatform at (0, 0.5, 60) — orange concrete
- [ ] FinishPortal (blue neon) at (0, 4.5, 60) with "FINISH" text
- [ ] At least 5 jumping platforms between start and finish
- [ ] One platform with a moving TweenScript
- [ ] Lighting set to daytime, sky added

---

## 🧠 Key Concepts Learned

| Concept | What It Does |
|---------|--------------|
| **Explorer hierarchy** | Game → Workspace → Parts map 1:1 to the 3D world |
| **Anchored** | If `true`, the part doesn't fall. If `false`, gravity applies |
| **TweenService** | Animates properties (position, size, color) smoothly over time |
| **TweenInfo** | Controls duration, easing style, loop count, ping-pong reversal |
| **SurfaceGui + TextLabel** | Put 2D UI text/images on 3D parts |
| **Spawn Location** | Mark a part as the player respawn point |

---

## 🔗 Session 2 Preview

Next session: **Movement & Jumping**  
You'll script your own movement system (no default Roblox character), with tuned jump height, gravity, and wall detection. This gives you full control over how the character feels.
