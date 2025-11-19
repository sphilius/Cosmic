# CLAUDE.md - AI Assistant Guide for CosmicSpell Development

**Last Updated:** 2025-11-19
**Project:** CosmicSpell - Blade & Sorcery VR Mod
**Purpose:** Guide for AI assistants (like Claude) working on this codebase

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Codebase Structure](#2-codebase-structure)
3. [Architecture & Design Patterns](#3-architecture--design-patterns)
4. [Development Workflows](#4-development-workflows)
5. [Coding Conventions](#5-coding-conventions)
6. [Key Systems & Components](#6-key-systems--components)
7. [Common Tasks & How-To](#7-common-tasks--how-to)
8. [Testing Guidelines](#8-testing-guidelines)
9. [Debugging & Troubleshooting](#9-debugging--troubleshooting)
10. [External Dependencies](#10-external-dependencies)
11. [Important Constraints](#11-important-constraints)
12. [Resources & References](#12-resources--references)

---

## 1. Project Overview

### What This Project Is
CosmicSpell is a C# game modification for the VR game "Blade & Sorcery". It implements physics-based magic spells using Unity's engine and the ThunderRoad game API. The mod runs as a compiled `.dll` injected at runtime via Harmony patching.

### Core Technologies
- **Language:** C# (.NET Framework 4.7.2)
- **Game Engine:** Unity (embedded in Blade & Sorcery)
- **Build System:** MSBuild / Visual Studio
- **Runtime Injection:** Harmony (0Harmony.dll)
- **Target Platform:** Windows PC (Steam)

### Project Structure Summary
```
8 C# source files (~1,332 lines total)
├── Core System: CosmicSpellCharge.cs (390 lines)
├── Merge Spells: 4 different spell implementations
├── Utilities: Utils.cs, PID.cs
└── Controllers: SunController.cs
```

### Key Design Philosophy
- **Physics-based gameplay:** Use Unity's physics engine for realistic force interactions
- **Component-based architecture:** MonoBehaviour components for game objects
- **Inheritance hierarchy:** Base classes from ThunderRoad API
- **VR-first design:** Hand tracking, gestures, spatial awareness

---

## 2. Codebase Structure

### Directory Layout
```
/home/user/Cosmic/
├── *.cs                        # Source files (root level)
├── Properties/                 # Assembly metadata
│   ├── AssemblyInfo.cs
│   ├── Settings.Designer.cs
│   └── Settings.settings
├── resources/                  # Assets
│   └── banner.png
├── CosmicSpell.csproj         # Build configuration
├── CosmicSpell.sln            # Visual Studio solution
├── app.config                 # .NET config
├── LICENSE                    # MIT License
├── UPDATES.md                 # Status report (generated)
└── CLAUDE.md                  # This file
```

### File Responsibilities

| File | Lines | Primary Responsibility | Key Classes |
|------|-------|------------------------|-------------|
| **CosmicSpellCharge.cs** | 390 | Core spell casting, item attraction, force physics | `CosmicSpellCharge`, `HeldItem`, `StaffBehaviour` |
| **CosmicSelfMerge.cs** | 401 | Black/white hole dual system, item storage | `CosmicSelfMerge`, `HoleSphereBehaviour` |
| **CosmicFireMerge.cs** | 165 | Fire spell, sun spawning, fireball projectiles | `CosmicFireMerge` |
| **CosmicGravityMerge.cs** | 116 | Gravity manipulation, G-force control | `CosmicGravityMerge` |
| **CosmicLightningMerge.cs** | 71 | Lightning spell, creature stunning/disarming | `CosmicLightningMerge` |
| **SunController.cs** | 81 | Sun object lifecycle, fireball spawning | `SunController` |
| **Utils.cs** | 86 | Extension methods, async spawning, pooling | `ExtensionMethods`, `Utils` |
| **PID.cs** | 22 | PID controller for physics calculations | `PID` |

### Namespace Organization
```csharp
CosmicSpell                    // Primary namespace
├── CosmicSpellCharge         // Main spell casting
├── CosmicSelfMerge           // Black/white hole merge
├── CosmicFireMerge           // Fire merge
├── CosmicGravityMerge        // Gravity merge
├── CosmicLightningMerge      // Lightning merge
├── SunController             // Sun behavior
├── HeldItem                  // Item component
├── HoleSphereBehaviour       // Hole sphere component
├── StaffBehaviour            // Staff component
├── HoleType                  // Enum (Black/White)
└── CastSource                // Enum (Left/Right/Staff/Imbue)

Utils.ExtensionMethods         // Utility namespace
├── GetOrAddComponent<T>()
├── SpawnAsync()
└── RefreshEffectPools()
```

---

## 3. Architecture & Design Patterns

### Class Hierarchy

#### Spell Casting Inheritance
```
ThunderRoad.SpellCastCharge (base class from game API)
    └── CosmicSpellCharge (core implementation)
        └── Used by all merge spells
```

#### Merge Spell Inheritance
```
ThunderRoad.SpellMergeData (base class from game API)
    ├── CosmicSelfMerge (black/white holes)
    ├── CosmicFireMerge (fire/sun)
    ├── CosmicGravityMerge (gravity control)
    └── CosmicLightningMerge (lightning)
```

#### MonoBehaviour Components
```
UnityEngine.MonoBehaviour (Unity base class)
    ├── HeldItem (attached to items being levitated)
    ├── HoleSphereBehaviour (attached to black/white hole spheres)
    ├── StaffBehaviour (attached to items in staff orbit)
    └── SunController (attached to sun objects)
```

### Key Design Patterns

#### 1. Component Pattern (Unity Standard)
Objects in Unity are composed of components. This mod adds custom components:

```csharp
// Example: Adding behavior to an item
item.gameObject.GetOrAddComponent<HeldItem>();
```

**When to use:**
- Adding behavior to game objects (items, effects, creatures)
- Need lifecycle methods (Start, Update, OnDestroy)
- Require Unity physics callbacks

#### 2. Extension Method Pattern
```csharp
// Utils.cs
public static class ExtensionMethods {
    public static T GetOrAddComponent<T>(this GameObject gameObject)
        where T : Component { ... }
}

// Usage
var component = item.gameObject.GetOrAddComponent<HeldItem>();
```

**When to use:**
- Adding utility methods to existing types
- Simplifying common operations
- Improving code readability

#### 3. Async Spawning Pattern
```csharp
// Async item spawning with callback
itemData.SpawnAsync(instance => {
    // Configure spawned item
    instance.transform.position = spawnPoint;
    instance.rb.isKinematic = false;
});
```

**When to use:**
- Spawning game objects (items, effects)
- Loading from game catalog
- Need to configure object after creation

#### 4. State Management Pattern
```csharp
private bool isActive;    // Spell active state
private bool isHeld;      // Object held state
private bool hasFired;    // Has triggered this frame

// Update state in Update() or Merge()
if (active && !isActive) {
    isActive = true;
    // Initialize
}
```

**When to use:**
- Tracking spell activation
- Managing component lifecycle
- Preventing duplicate operations

#### 5. Force Physics Pattern
```csharp
// Mass-aware force application
float forceMultiplier = item.rb.mass / 2.0f;
item.rb.AddForce(direction * strength * forceMultiplier);
```

**When to use:**
- Applying forces to rigidbodies
- Physics-based item manipulation
- Realistic weight-based interactions

---

## 4. Development Workflows

### Build & Deployment Process

#### 1. Local Development Build
```bash
# Using MSBuild (from VS Developer Command Prompt)
msbuild CosmicSpell.sln /p:Configuration=Debug

# Using Visual Studio
# Press F6 or Build > Build Solution
```

#### 2. Post-Build Auto-Deployment
The `.csproj` includes post-build events that automatically copy the compiled DLL:

```xml
<!-- From CosmicSpell.csproj -->
<Target Name="PostBuild" AfterTargets="PostBuildEvent">
  <Exec Command="copy /Y $(TargetPath) &quot;C:\Program Files (x86)\Steam\steamapps\common\Blade &amp; Sorcery\BladeAndSorcery_Data\StreamingAssets\Mods\Cosmic&quot;
copy /Y $(TargetPath) &quot;C:\Users\atrag\code\BasSDK\BuildStaging\Catalog\Cosmic&quot;" />
</Target>
```

**Deployment Locations:**
1. **Game Mod Folder:** `Blade & Sorcery\BladeAndSorcery_Data\StreamingAssets\Mods\Cosmic\`
2. **SDK Build Staging:** `BasSDK\BuildStaging\Catalog\Cosmic\`

#### 3. Testing in Game
1. Build the project
2. Post-build copies DLL to game directory
3. Launch Blade & Sorcery
4. Game loads mod via Harmony injection
5. Test spells in VR

### Git Workflow

#### Current Branch
```bash
# Working on feature branch
git checkout claude/repo-analysis-report-018DFbgeQppMzyWpB3ycKuFd
```

#### Commit Pattern (from history)
```
06469a3 Yearly update lol
3e89bdc Pretty late release update
a49cf95 Add merges
78762cd Rebranded. Added much functionality.
044d6e4 Create LICENSE
5909399 'First' commit
```

**Observed Pattern:**
- Infrequent commits (6 total)
- Large feature additions per commit
- Annual maintenance updates
- Casual commit messages

#### Recommended Workflow for AI Assistants
```bash
# 1. Make changes to code files
# 2. Test locally if possible
# 3. Commit with descriptive message
git add .
git commit -m "Add gravity spell G-force display feature"

# 4. Push to feature branch
git push -u origin claude/repo-analysis-report-018DFbgeQppMzyWpB3ycKuFd
```

### Debugging Workflow

#### In-Game Debugging
```csharp
// Use Unity's Debug.Log for console output
Debug.Log($"Spell activated: {GetSide()}");
Debug.LogError("Failed to spawn item");
Debug.LogWarning("Item is null, skipping");
```

#### Console Commands
```csharp
// Register console commands for runtime debugging
// (Requires IngameDebugConsole integration)
EventManager.onLevelLoad += (LevelData data, EventTime time) => {
    // Initialization logic
};
```

#### VR Testing Checklist
- [ ] Spell activates with hand gesture
- [ ] Items respond to forces correctly
- [ ] Visual effects appear and play
- [ ] Audio effects trigger
- [ ] No null reference exceptions
- [ ] Performance is acceptable (no frame drops)

---

## 5. Coding Conventions

### Naming Conventions

#### Fields & Properties
```csharp
// Private fields: camelCase
private bool isActive;
private float attractRadius;
private Item sunInstance;

// Public fields: camelCase (Unity convention)
public float maxGravityForce = 2.0f;
public int sunNumFireballs = 10;

// Properties: PascalCase (if used)
public bool IsActive { get; private set; }
```

#### Methods
```csharp
// Public methods: PascalCase
public void Fire(bool active) { }
public void PullItemToPoint(Item item, Vector3 target, float force) { }

// Private methods: PascalCase (consistent with public)
private void PointItemFlyRefAtTarget(Item item, Vector3 target, float lerp) { }
```

#### Classes & Types
```csharp
// Classes: PascalCase
public class CosmicSpellCharge { }
public class HeldItem { }

// Enums: PascalCase
public enum CastSource { Left, Right, Staff, Imbue }
public enum HoleType { White, Black }
```

### Code Style

#### Indentation & Spacing
- **Indentation:** 4 spaces (not tabs)
- **Braces:** Opening brace on same line
- **Line length:** No strict limit, but keep readable

```csharp
// Good
public void Method() {
    if (condition) {
        DoSomething();
    }
}

// Avoid
public void Method()
{
    if (condition)
    {
        DoSomething();
    }
}
```

#### Using Directives
```csharp
// Order: System, Unity, ThunderRoad, Third-party, Internal
using System;
using System.Collections.Generic;
using System.Linq;
using UnityEngine;
using ThunderRoad;
using HarmonyLib;
using Utils.ExtensionMethods;
```

#### LINQ Usage
```csharp
// Prefer LINQ for collections (common in this codebase)
items = GetItemListInRadius(origin, radius).ToList();
items.Where(item => !previousItems.Contains(item))
     .ToList()
     .ForEach(item => item.HeldItem()?.Set(source));
```

#### Null-Conditional Operators
```csharp
// Heavy use of ?. and ?? operators
item?.HeldItem()?.Set(source);
item = item ?? GetComponent<Item>();
```

### Configuration Values

#### Magic Numbers (Current Practice)
```csharp
// Currently: Hard-coded values as public fields
public float attractRadius = 10.0f;
public float attractStrength = 70.0f;
public float throwVelocity = 5.0f;
```

#### Best Practice (Recommended)
```csharp
// Future: Extract to constants or config file
public const float DEFAULT_ATTRACT_RADIUS = 10.0f;
public const float DEFAULT_ATTRACT_STRENGTH = 70.0f;

// Or use [SerializeField] for Unity inspector
[SerializeField] private float attractRadius = 10.0f;
```

### Error Handling

#### Current Practice
```csharp
// Minimal error handling (needs improvement)
try {
    storedObject.transform.position = item.transform.position;
} catch { }  // Empty catch - BAD!
```

#### Recommended Practice
```csharp
// Proper error handling
try {
    if (storedObject == null) {
        Debug.LogWarning("Stored object is null, skipping");
        return;
    }
    storedObject.transform.position = item.transform.position;
} catch (Exception ex) {
    Debug.LogError($"Failed to position stored object: {ex.Message}");
}
```

---

## 6. Key Systems & Components

### 6.1 Core Spell Casting System

**File:** `CosmicSpellCharge.cs`

#### Key Concepts
- **Cast Sources:** Left hand, right hand, staff, imbue (weapon enchantment)
- **Item Attraction:** Pulls objects within radius toward target point
- **Force Modulation:** Grip pressure controls force strength
- **Item States:** Active (being pulled), Suspended (floating), Released (thrown)

#### Critical Methods
```csharp
// Main update loop (called every frame)
public override void UpdateCaster() {
    // 1. Check hand grip state
    // 2. Get items in radius
    // 3. Update item states (add/remove from tracking)
    // 4. Apply forces (pull or suspend)
}

// Activates spell casting
public override void Fire(bool active) {
    // Set up initial state when active = true
    // Clean up and release items when active = false
}

// Throws all held items
public void Throw(Vector3 velocity, CastSource source) {
    // Release items with velocity
}
```

#### Item Filtering Logic
```csharp
public IEnumerable<Item> GetItemListInRadius(Vector3 origin, float radius) {
    return Item.list.Where(
        item => Vector3.Distance(item.transform.position, origin) < radius
             && item.data.type != ItemPhysic.Type.Body         // No bodies
             && !item.isGripped                                // Not held by player
             && item.handlers.Count() == 0                     // Not being handled
             && (item.lastHandler == null || !item.lastHandler.isHandlingSameObject)
             && item.holder == null                            // Not in holder
             && !item.rb.isKinematic                          // Physics enabled
             && item.itemId != "BlackHoleSphere"              // Not special items
             && item.itemId != "WhiteHoleSphere");
}
```

**Important:** This filter is critical - changing it affects all spell interactions.

### 6.2 HeldItem Component

**File:** `CosmicSpellCharge.cs` (nested class)

#### Purpose
Tracks items being manipulated by spells. Handles multiple simultaneous spell sources.

#### Key Features
- **Multi-source tracking:** Can be affected by left hand, right hand, staff, and imbue simultaneously
- **Gravity control:** Disables gravity while held
- **PID rotation:** Uses PID controller for smooth rotation (currently commented out)
- **State restoration:** Restores original gravity state when released

#### Usage Pattern
```csharp
// Adding to an item
item.HeldItem()?.Set(CastSource.Left);

// Removing from an item
item.HeldItem()?.Reset(CastSource.Left);

// Extension method for safe access
public static HeldItem HeldItem(this Item item) {
    return item?.gameObject.GetOrAddComponent<HeldItem>();
}
```

### 6.3 Merge Spell System

**Files:** `Cosmic*Merge.cs`

#### Base Class
All merge spells inherit from `ThunderRoad.SpellMergeData`:

```csharp
public class CosmicFireMerge : SpellMergeData {
    // Override lifecycle methods
    public override void Load(Mana mana) { }
    public override void Merge(bool active) { }
    public override void Update() { }
    public override void Unload() { }
}
```

#### Lifecycle
1. **Load:** Called once when spell data is loaded from catalog
2. **Merge:** Called when player merges hands (active = true/false)
3. **Update:** Called every frame while spell exists
4. **Unload:** Called when spell is unloaded

#### Current Charge
```csharp
// Base class provides currentCharge (0.0 to 1.0)
if (currentCharge == 1.0f) {
    // Spell fully charged - execute powerful version
} else {
    // Spell not charged - cancel or weaker version
}
```

### 6.4 Black/White Hole System

**File:** `CosmicSelfMerge.cs`

#### Dual Hole Architecture
```
CosmicSelfMerge (orchestrator)
    ├── blackHoleInstance (Item)
    │   └── HoleSphereBehaviour (component)
    │       ├── Attracts items
    │       ├── Stores items in queue
    │       └── Pulls objects toward center
    └── whiteHoleInstance (Item)
        └── HoleSphereBehaviour (component)
            ├── Repulses items
            ├── Ejects stored items from black hole
            └── Pushes objects away
```

#### Item Storage Queue
```csharp
Queue<GameObject> storedItems = new Queue<GameObject>();

// Store item (black hole)
storedItems.Enqueue(rigidbody.gameObject);
collider.gameObject.SetActive(false);  // Hide item

// Retrieve item (white hole)
GameObject storedObject = storedItems.Dequeue();
storedObject.SetActive(true);  // Show item
TriggerHeadThrow(storedObject.GetComponent<Rigidbody>());
```

#### Force Application
```csharp
// Black hole: Pull force
var diff = item.transform.position - rb.gameObject.transform.position;
rb.AddForce(diff.normalized * rb.mass * pullForce / Math.Max(diff.magnitude, 1.0f));

// White hole: Push force
var diff = rb.gameObject.transform.position - item.transform.position;
rb.AddForce(diff.normalized * rb.mass * pushForce / Math.Max(diff.magnitude, 1.0f));
```

### 6.5 Fire/Sun System

**Files:** `CosmicFireMerge.cs`, `SunController.cs`

#### Sun Object Lifecycle
```
1. Merge activated → Spawn sun at merge point
2. Sun follows merge point (kinematic)
3. Scale with charge level
4. Release merge → Throw sun with velocity
5. Sun becomes physics object → Enables collision detection
6. Collision detected → Spawn fireball burst
7. All fireballs spawned → Despawn sun
```

#### Fireball Spawning
```csharp
// Spawn single fireball with velocity
fireballItem.SpawnAsync(fireball => {
    fireball.transform.position = sun.position + randomOffset;
    fireball.rb.isKinematic = true;  // Start frozen
    ThrowFireball(fireball, velocity);
});

// Throw at closest enemy
Vector3 targetHead = GetClosestCreatureHead(fireball);
Vector3 velocity = (targetHead - fireball.transform.position).normalized * 30.0f;
```

#### Projectile Configuration
```csharp
ItemMagicProjectile component = fireball.GetComponent<ItemMagicProjectile>();
component.guided = false;                // No homing
component.speed = fireballSpeed;         // 50.0f
component.allowDeflect = true;           // Can be blocked
component.deflectEffectData = deflectEffect;
component.Fire(velocity, effectData, shooterRagdoll: Player.currentCreature.ragdoll);
```

### 6.6 Gravity System

**File:** `CosmicGravityMerge.cs`

#### Global Gravity Modification
```csharp
// IMPORTANT: This modifies Physics.gravity for entire scene!
Physics.gravity = GetHandsPointingQuaternion() * Vector3.forward * 9.8f * GetHandDistanceInGs();

// Reset on player respawn
EventManager.onPlayerSpawn += (Player player) => {
    Physics.gravity = new Vector3(0, -9.81f, 0);
};
```

#### Hand Direction Calculation
```csharp
// Average orientation of both hands
var lookDirection = Quaternion.Slerp(
    Quaternion.LookRotation(rightHand.transform.right * -1.0f),
    Quaternion.LookRotation(leftHand.transform.right * -1.0f),
    0.5f
);

// Snap to up/down if both grips pressed
if (bothGripsPressed) {
    return (angleUp < angleDown) ? Quaternion.LookRotation(Vector3.up)
                                 : Quaternion.LookRotation(Vector3.down);
}
```

#### G-Force from Hand Distance
```csharp
float GetHandDistanceInGs() {
    if (bothGripsPressed) return 1.0f;

    float distance = Vector3.Distance(leftHand.position, rightHand.position);
    return Mathf.Clamp(distance - 0.3f, 0f, maxGravityForce / 2.0f) * 2.0f;
}
```

### 6.7 PID Controller

**File:** `PID.cs`

#### Purpose
Implements Proportional-Integral-Derivative control for smooth physics-based rotation.

#### Usage in HeldItem
```csharp
public PID headingPid = new PID(40, 0, 0.2382979f);  // P, I, D gains
public PID slowingPid = new PID(10, 0, 0.2553191f);

public void Rotate(Quaternion targetDiff) {
    // Slow angular velocity
    item.rb.AddTorque(slowingPid.Update(-item.rb.angularVelocity, Time.deltaTime));

    // Orient toward target
    var currentHeading = item.transform.forward;
    var targetHeading = targetDiff * startHeading;
    var error = Vector3.Cross(currentHeading, targetHeading);
    item.rb.AddTorque(-headingPid.Update(error, Time.deltaTime));
}
```

---

## 7. Common Tasks & How-To

### Task 1: Adding a New Merge Spell

#### Step 1: Create New Class File
```csharp
using System;
using UnityEngine;
using ThunderRoad;

namespace CosmicSpell {
    class CosmicIceMerge : SpellMergeData {
        // Configuration fields
        public float freezeRadius = 5.0f;
        public float freezeDuration = 3.0f;

        private bool isActive;
        private EffectInstance iceEffect;

        public override void Load(Mana mana) {
            base.Load(mana);
            // Load catalog data (effects, items, damagers)
        }

        public override void Merge(bool active) {
            base.Merge(active);
            if (active && !isActive) {
                isActive = true;
                // Initialize spell
            } else if (!active) {
                isActive = false;
                // Clean up
            }
        }

        public override void Update() {
            base.Update();
            if (isActive) {
                // Update spell state each frame
            }
        }

        public override void Unload() {
            base.Unload();
            // Clean up resources
        }
    }
}
```

#### Step 2: Add to Project
1. Save as `CosmicIceMerge.cs` in root directory
2. Visual Studio will detect and add to project
3. Or manually add to `.csproj`:
```xml
<Compile Include="CosmicIceMerge.cs" />
```

#### Step 3: Build & Test
```bash
# Build project
msbuild CosmicSpell.sln /p:Configuration=Debug

# DLL auto-copies to game directory
# Launch Blade & Sorcery to test
```

### Task 2: Modifying Force Physics

#### Changing Attraction Strength
**File:** `CosmicSpellCharge.cs`

```csharp
// Find these fields at top of class
public float attractStrength = 70.0f;  // Change this value

// Or modify the force application
public void PullItemToPoint(Item item, Vector3 target, float forceMultiplier = 1) {
    Vector3 forceDirection = target - item.transform.position;

    // Modify force calculation here
    float customForce = attractStrength * forceMultiplier * MyCustomCalculation();
    item.rb.AddForce(forceDirection.normalized * customForce);
}
```

#### Adding Distance-Based Falloff
```csharp
public void PullItemToPoint(Item item, Vector3 target, float forceMultiplier = 1) {
    Vector3 forceDirection = target - item.transform.position;
    float distance = forceDirection.magnitude;

    // Inverse square falloff
    float falloff = 1.0f / (distance * distance);

    // Apply force with falloff
    item.rb.AddForce(forceDirection.normalized * attractStrength * falloff * forceMultiplier);
}
```

### Task 3: Adding Visual Effects

#### Loading Effect from Catalog
```csharp
private EffectData myEffectData;

public override void Load(Mana mana) {
    base.Load(mana);
    // Load effect data by ID (must exist in game catalog)
    myEffectData = Catalog.GetData<EffectData>("EffectIdFromCatalog");
}
```

#### Spawning and Playing Effect
```csharp
// Spawn at transform
EffectInstance effect = myEffectData.Spawn(transform);
effect.Play();

// Spawn at position/rotation
EffectInstance effect = myEffectData.Spawn(position, rotation);
effect.Play();

// Attach to parent transform
effect.SetParent(parentTransform);

// Set source and target (for beam effects)
effect.SetSource(sourceTransform);
effect.SetTarget(targetTransform);

// Modulate intensity and speed
effect.SetIntensity(0.5f);  // 0.0 to 1.0
effect.SetSpeed(2.0f);      // Speed multiplier
```

#### Cleaning Up Effects
```csharp
// Stop and despawn
effect.Stop();
effect.Despawn();

// In Unload() method
public override void Unload() {
    base.Unload();
    myEffect?.Stop();
    myEffect?.Despawn();
    myEffect = null;
}
```

### Task 4: Spawning Items

#### Async Item Spawning (Preferred)
```csharp
// Load item data
ItemPhysic itemData = Catalog.GetData<ItemPhysic>("ItemIdFromCatalog");

// Spawn asynchronously with callback
itemData.SpawnAsync(instance => {
    // Configure spawned item
    instance.transform.position = spawnPosition;
    instance.transform.rotation = spawnRotation;
    instance.transform.localScale = Vector3.one * 2.0f;

    // Set physics properties
    instance.rb.isKinematic = false;
    instance.rb.useGravity = true;
    instance.rb.AddForce(launchVelocity, ForceMode.Impulse);

    // Trigger throw state
    instance.Throw();

    // Add custom component
    instance.gameObject.GetOrAddComponent<MyCustomBehaviour>();
});
```

#### Synchronous Spawning (Utility Method)
```csharp
// Using Utils extension method
Item spawnedItem = await Utils.Utils.SpawnItemSync("ItemIdFromCatalog");
spawnedItem.transform.position = spawnPosition;
```

### Task 5: Filtering & Querying Items

#### Getting Items in Radius
```csharp
// Use existing method from CosmicSpellCharge
IEnumerable<Item> nearbyItems = GetItemListInRadius(origin, radius);

// Custom filtering with LINQ
var weapons = Item.list.Where(item =>
    item.data.type == ItemPhysic.Type.Weapon &&
    Vector3.Distance(item.transform.position, origin) < radius &&
    !item.isGripped
).ToList();
```

#### Finding Specific Items
```csharp
// Find by item ID
Item specific = Item.list.Find(item => item.itemId == "TargetItemId");

// Find closest item
Item closest = Item.list
    .Where(item => /* filter conditions */)
    .OrderBy(item => Vector3.Distance(item.transform.position, origin))
    .FirstOrDefault();
```

### Task 6: Creature Interactions

#### Finding Creatures
```csharp
// All creatures except player
var enemies = Creature.list.Where(c =>
    c != Player.currentCreature &&
    c.state != Creature.State.Dead
);

// Closest living enemy
Creature closest = Creature.list
    .Where(c => c != Player.currentCreature && c.state != Creature.State.Dead)
    .OrderBy(c => Vector3.Distance(c.transform.position, origin))
    .FirstOrDefault();
```

#### Applying Actions to Creatures
```csharp
// Stun/shock
creature.ragdoll.SetState(Ragdoll.State.Inert);
creature.TryAction(new ElectrocutionAction(1.0f, 1.0f, powered: true));

// Disarm
creature.handLeft.UnGrab(false);
creature.handRight.UnGrab(false);

// Force weapon drop
creature.equipment.GetAllHeldItems().ForEach(item => {
    item.handlers.ToList().ForEach(handler => handler.TryRelease());
});
```

#### Getting Creature Body Parts
```csharp
// Head position
Vector3 headPos = creature.ragdoll.headPart.transform.position;

// Specific bone
Transform hand = creature.animator.GetBoneTransform(HumanBodyBones.RightHand);
Transform chest = creature.animator.GetBoneTransform(HumanBodyBones.Chest);
```

---

## 8. Testing Guidelines

### Manual Testing Requirements

Since this project lacks automated tests, manual testing in VR is essential.

#### Pre-Build Checklist
- [ ] Code compiles without errors
- [ ] No null reference warnings
- [ ] All using directives are necessary
- [ ] No commented-out code (or commented with reason)

#### Post-Build VR Testing
- [ ] Spell activates correctly with hand gestures
- [ ] Items respond to forces as expected
- [ ] Visual effects appear and animate
- [ ] Audio effects play correctly
- [ ] No performance issues (maintain 90+ FPS in VR)
- [ ] No game crashes or exceptions

#### Spell-Specific Tests

**CosmicSpellCharge (Core):**
- [ ] Items attract when casting
- [ ] Items suspend when grip released
- [ ] Items throw with hand velocity
- [ ] Staff mode works with imbued weapons
- [ ] Imbue impact triggers attraction

**CosmicSelfMerge (Holes):**
- [ ] Black and white holes spawn on merge
- [ ] Black hole stores items on contact
- [ ] White hole ejects stored items
- [ ] Tracking throws at enemy heads
- [ ] Telekinesis grab works on holes

**CosmicFireMerge (Fire):**
- [ ] Sun spawns at merge point
- [ ] Sun scales with charge
- [ ] Sun throws with velocity
- [ ] Collision spawns fireball burst
- [ ] Fireballs track to enemies

**CosmicGravityMerge (Gravity):**
- [ ] Gravity direction follows hands
- [ ] G-force displays correctly
- [ ] Hand distance affects magnitude
- [ ] Gravity resets on respawn
- [ ] Both grips snaps to up/down

**CosmicLightningMerge (Lightning):**
- [ ] Creatures stunned in radius
- [ ] Creatures drop weapons
- [ ] Shock effect applies

### Common Issues to Check

#### Null Reference Exceptions
```csharp
// BAD: Potential null reference
item.rb.AddForce(force);

// GOOD: Null checking
if (item?.rb != null) {
    item.rb.AddForce(force);
}
```

#### Rigidbody Kinematic State
```csharp
// Items won't respond to forces if kinematic
if (item.rb.isKinematic) {
    Debug.LogWarning($"Item {item.itemId} is kinematic!");
}
```

#### Effect Cleanup
```csharp
// Ensure effects are properly despawned
public override void Unload() {
    base.Unload();
    effect?.Stop();
    effect?.Despawn();
    effect = null;  // Clear reference
}
```

---

## 9. Debugging & Troubleshooting

### Logging & Debug Output

#### Console Logging
```csharp
// Use Unity's Debug.Log for console output
Debug.Log("Spell activated");
Debug.Log($"Items in radius: {items.Count}");
Debug.LogWarning("Item is null, using default");
Debug.LogError("Failed to spawn item!");
```

#### Conditional Logging
```csharp
#if DEBUG
    Debug.Log($"Force applied: {force.magnitude}");
#endif
```

### Common Problems & Solutions

#### Problem: Items Not Attracting
**Symptoms:** Items don't move when spell is cast

**Possible Causes:**
1. Item is kinematic: `item.rb.isKinematic == true`
2. Item is gripped: `item.isGripped == true`
3. Item outside radius: `distance > attractRadius`
4. Item filtered out: Check `GetItemListInRadius()` conditions

**Debug:**
```csharp
Debug.Log($"Item count: {items.Count}");
foreach (var item in Item.list) {
    float dist = Vector3.Distance(item.transform.position, origin);
    Debug.Log($"{item.itemId}: dist={dist}, kinematic={item.rb.isKinematic}, gripped={item.isGripped}");
}
```

#### Problem: Effects Not Showing
**Symptoms:** Visual effects don't appear

**Possible Causes:**
1. Effect not loaded from catalog: `effectData == null`
2. Effect not spawned: `effectInstance == null`
3. Effect not playing: Forgot to call `Play()`
4. Wrong effect ID in catalog

**Debug:**
```csharp
Debug.Log($"Effect data: {effectData != null}");
Debug.Log($"Effect instance: {effectInstance != null}");
if (effectInstance != null) {
    Debug.Log($"Effect playing: {effectInstance.isPlaying}");
}
```

#### Problem: Spell Not Activating
**Symptoms:** Merge() not called

**Possible Causes:**
1. Spell not registered in game catalog
2. Hand gesture not recognized
3. Charge level too low: `currentCharge < 1.0f`

**Debug:**
```csharp
public override void Merge(bool active) {
    Debug.Log($"Merge called: active={active}, charge={currentCharge}");
    base.Merge(active);
}
```

#### Problem: Performance Issues
**Symptoms:** Frame drops, stuttering in VR

**Possible Causes:**
1. Too many items in scene
2. Expensive LINQ queries every frame
3. Effect spawning without pooling
4. Continuous physics calculations

**Solutions:**
```csharp
// Cache LINQ results instead of recalculating
private List<Item> cachedItems;
private float lastCacheTime;

void UpdateCache() {
    if (Time.time - lastCacheTime > 0.1f) {  // Update every 100ms
        cachedItems = GetItemListInRadius(origin, radius).ToList();
        lastCacheTime = Time.time;
    }
}
```

### Debugging with VR Headset

#### Visual Debugging
```csharp
// Draw debug lines in VR (visible in scene view, not game view)
Debug.DrawLine(startPos, endPos, Color.red, 1.0f);
Debug.DrawRay(origin, direction, Color.green, 1.0f);
```

#### In-Game Text Display
```csharp
// Use TextMesh for in-game debugging (like gravity spell)
private GameObject debugTextObject;
private TextMesh debugText;

void Start() {
    debugTextObject = new GameObject("Debug Text");
    debugText = debugTextObject.AddComponent<TextMesh>();
    debugText.fontSize = 100;
    debugText.anchor = TextAnchor.MiddleCenter;
    debugTextObject.transform.localScale = Vector3.one * 0.01f;
}

void Update() {
    debugText.text = $"Force: {force.magnitude:F2}";
    debugTextObject.transform.position = playerHead.position + playerHead.forward * 2.0f;
    debugTextObject.transform.rotation = Quaternion.LookRotation(debugTextObject.transform.position - playerHead.position);
}
```

---

## 10. External Dependencies

### Unity Engine Modules

| Module | Purpose | Usage in Project |
|--------|---------|------------------|
| **UnityEngine.CoreModule** | Core Unity functionality | Transform, GameObject, MonoBehaviour, Time |
| **UnityEngine.PhysicsModule** | Physics simulation | Rigidbody, Collider, Physics.gravity, forces |
| **UnityEngine.ParticleSystemModule** | Particle effects | Via EffectVfx integration |
| **UnityEngine.AudioModule** | Audio playback | Via EffectAudio integration |
| **UnityEngine.AnimationModule** | Animation system | Animator.GetBoneTransform() |
| **UnityEngine.VFXModule** | Visual effects graph | EffectVfx.vfx.SetInt/SetVector3 |

### ThunderRoad API (Game)

| Class | Purpose | Usage in Project |
|-------|---------|------------------|
| **SpellCastCharge** | Base class for spell casting | CosmicSpellCharge inherits |
| **SpellMergeData** | Base class for merge spells | All merge spells inherit |
| **Item** | Game item representation | Item manipulation, spawning |
| **Creature** | NPC/character representation | Creature targeting, actions |
| **Mana** | Player mana/magic system | Spell loading, merge point |
| **EffectData** | Effect definitions | Loading VFX/audio effects |
| **EffectInstance** | Active effect instance | Playing/stopping effects |
| **Catalog** | Asset catalog system | Loading items, effects, data |
| **Player** | Player character | Player.currentCreature access |

### Third-Party Libraries

#### Harmony (0Harmony.dll)
**Purpose:** Runtime method patching/hooking

**Version:** Not specified in project (likely latest compatible with game)

**Usage in Project:**
```csharp
using HarmonyLib;
// Used for potential runtime patching (not heavily used in current code)
```

**Documentation:** https://harmony.pardeike.net/

#### IngameDebugConsole
**Purpose:** In-game console for debugging

**Usage in Project:**
```csharp
// Refresh effect pools on level load
EventManager.onLevelLoad += (LevelData data, EventTime time) =>
    Utils.Utils.RefreshEffectPools();
```

### .NET Framework 4.7.2

**Standard Libraries Used:**
- `System` - Basic types, Math, exceptions
- `System.Collections.Generic` - List, Queue, IEnumerable
- `System.Linq` - LINQ queries
- `System.Threading.Tasks` - Async operations

---

## 11. Important Constraints

### Technical Limitations

#### 1. VR Performance Requirements
- **Target Frame Rate:** 90 FPS minimum (for smooth VR)
- **Impact:** Expensive operations cause motion sickness
- **Guidelines:**
  - Avoid complex calculations in Update()
  - Cache LINQ query results
  - Use coroutines for multi-frame operations
  - Limit particle effect complexity

#### 2. Unity Physics Constraints
- **Fixed Update Rate:** Physics calculations occur at fixed intervals
- **Force Application:** Must use AddForce() in Update() or FixedUpdate()
- **Rigidbody Requirements:** Items must have Rigidbody component
- **Kinematic Objects:** Cannot apply forces to kinematic rigidbodies

#### 3. Game API Limitations
- **Catalog Dependencies:** All items/effects must exist in game catalog
- **ThunderRoad Version:** Tied to specific game version
- **Modding API:** Limited to exposed ThunderRoad API
- **Save System:** Spell state not persisted across game sessions

#### 4. Build System Constraints
- **.NET Framework 4.7.2:** Cannot use newer C# features
- **DLL Output:** Must compile to library (not executable)
- **References:** All Unity/ThunderRoad DLLs must be locally available
- **Post-Build Paths:** Hard-coded deployment paths (not portable)

### Coding Constraints

#### 1. No Async/Await in Unity Update Methods
```csharp
// BAD: Don't use async in Update
public async void Update() {
    await SomeOperation();
}

// GOOD: Use coroutines instead
public void Update() {
    StartCoroutine(UpdateCoroutine());
}

IEnumerator UpdateCoroutine() {
    // Do work over multiple frames
    yield return new WaitForSeconds(1.0f);
}
```

#### 2. Component Lifecycle
```csharp
// Components can be destroyed at any time
if (component == null) {
    // Unity's null check works even for destroyed objects
}

// Use null-conditional operators
component?.Method();
```

#### 3. Physics Timing
```csharp
// Forces applied in Update() are queued until FixedUpdate()
void Update() {
    item.rb.AddForce(force);  // OK, but may feel delayed
}

// For immediate physics response, use FixedUpdate()
void FixedUpdate() {
    item.rb.AddForce(force);  // Better for responsive physics
}
```

### Design Constraints

#### 1. Single-Player Focus
- No multiplayer/network code
- Player.currentCreature is always valid
- Only one player exists in scene

#### 2. VR Input Only
- No keyboard/mouse support
- Must use hand tracking and gestures
- PlayerControl API for hand input

#### 3. Catalog-Driven Design
- Cannot create new item types at runtime
- Must use existing game items/effects
- Limited to catalog IDs that exist in game

---

## 12. Resources & References

### Official Documentation

#### Unity Documentation
- **Physics:** https://docs.unity3d.com/Manual/PhysicsSection.html
- **Scripting API:** https://docs.unity3d.com/ScriptReference/
- **MonoBehaviour:** https://docs.unity3d.com/ScriptReference/MonoBehaviour.html
- **Rigidbody:** https://docs.unity3d.com/ScriptReference/Rigidbody.html

#### Blade & Sorcery Modding
- **Official Wiki:** https://www.bladeandsorcery.com/wiki/ (if available)
- **Modding Discord:** Community discussions and support
- **ThunderRoad Source:** Decompiled game code for API reference

### Code Examples & Patterns

#### Example: Creating a Simple Merge Spell
```csharp
using UnityEngine;
using ThunderRoad;

namespace CosmicSpell {
    class CosmicExampleMerge : SpellMergeData {
        private EffectData myEffect;
        private EffectInstance effectInstance;

        public override void Load(Mana mana) {
            base.Load(mana);
            myEffect = Catalog.GetData<EffectData>("SpellFireball");
        }

        public override void Merge(bool active) {
            base.Merge(active);
            if (active) {
                effectInstance = myEffect.Spawn(mana.mergePoint);
                effectInstance.Play();
            } else {
                effectInstance?.Stop();
                effectInstance?.Despawn();
            }
        }
    }
}
```

#### Example: Applying Force to Items
```csharp
// Get items in radius
var items = Item.list.Where(item =>
    Vector3.Distance(item.transform.position, origin) < radius &&
    !item.isGripped &&
    !item.rb.isKinematic
);

// Apply force to each
foreach (var item in items) {
    Vector3 direction = (target - item.transform.position).normalized;
    float forceMagnitude = item.rb.mass * strength;
    item.rb.AddForce(direction * forceMagnitude);
}
```

### Useful LINQ Patterns

```csharp
// Find closest item
Item closest = items.OrderBy(i =>
    Vector3.Distance(i.transform.position, origin)
).FirstOrDefault();

// Filter and execute action
items.Where(i => i.data.type == ItemPhysic.Type.Weapon)
     .ToList()
     .ForEach(i => i.Throw());

// New items in list (difference)
var newItems = currentItems.Where(i => !previousItems.Contains(i)).ToList();

// Removed items (difference)
var removed = previousItems.Where(i => !currentItems.Contains(i)).ToList();
```

### Performance Tips

```csharp
// Cache expensive lookups
private List<Item> cachedWeapons;

void CacheWeapons() {
    cachedWeapons = Item.list
        .Where(i => i.data.type == ItemPhysic.Type.Weapon)
        .ToList();
}

// Use for loop instead of foreach for better performance
for (int i = 0; i < items.Count; i++) {
    items[i].DoSomething();
}

// Avoid allocations in Update()
// BAD:
void Update() {
    var list = new List<Item>();  // Allocates every frame!
}

// GOOD:
private List<Item> reusableList = new List<Item>();
void Update() {
    reusableList.Clear();
    // Use reusableList
}
```

---

## Quick Reference Card

### File to Modify for Common Tasks

| Task | File | Method/Section |
|------|------|----------------|
| Change attraction force | CosmicSpellCharge.cs | attractStrength field |
| Modify throw velocity | CosmicSpellCharge.cs | throwVelocity field |
| Adjust fireball count | CosmicFireMerge.cs | sunNumFireballs field |
| Change gravity max | CosmicGravityMerge.cs | maxGravityForce field |
| Modify hole forces | CosmicSelfMerge.cs | pullForce, pushForce fields |
| Add new merge spell | Create new Cosmic*Merge.cs | Inherit SpellMergeData |
| Change item filters | CosmicSpellCharge.cs | GetItemListInRadius() |
| Modify PID tuning | PID.cs or HeldItem | PID constructor parameters |

### Key Keyboard Shortcuts (Visual Studio)

| Shortcut | Action |
|----------|--------|
| F5 | Start debugging |
| F6 | Build solution |
| Ctrl+K, Ctrl+D | Format document |
| F12 | Go to definition |
| Ctrl+. | Quick actions |
| Ctrl+Shift+B | Build solution |

### Git Commands Quick Reference

```bash
# Check status
git status

# Stage changes
git add CosmicSpellCharge.cs

# Commit
git commit -m "Improve item attraction physics"

# Push to feature branch
git push -u origin claude/repo-analysis-report-018DFbgeQppMzyWpB3ycKuFd

# View recent commits
git log --oneline -5
```

---

## AI Assistant Best Practices

### When Helping with This Project

1. **Always Check Current State**
   - Read relevant files before suggesting changes
   - Understand context and existing patterns
   - Check for similar implementations elsewhere

2. **Maintain Consistency**
   - Follow existing naming conventions
   - Use similar code structure
   - Match indentation and style

3. **Consider VR Performance**
   - Avoid expensive operations in Update()
   - Cache results when possible
   - Test in VR if modifications are significant

4. **Document Changes**
   - Add comments for complex logic
   - Update this file if architecture changes
   - Keep UPDATES.md current

5. **Safety First**
   - Add null checks
   - Handle exceptions properly
   - Validate input parameters

6. **Test Thoroughly**
   - Compile before committing
   - Consider edge cases
   - Recommend VR testing checklist

---

**End of CLAUDE.md**

*This document should be updated as the codebase evolves. Last updated: 2025-11-19*
