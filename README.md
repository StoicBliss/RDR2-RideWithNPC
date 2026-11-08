# Ride With NPC for Red Dead Redemption 2

[![Red Dead Redemption 2](https://img.shields.io/badge/Game-Red%20Dead%20Redemption%202-red.svg)](https://www.rockstargames.com/reddeadredemption2)
[![ScriptHookRDR2 V2](https://img.shields.io/badge/ScriptHookRDR2-v2.0+-orange.svg)](https://www.nexusmods.com/reddeadredemption2/mods/1472)
[![Platform](https://img.shields.io/badge/Platform-PC%20%28x64%29-lightgrey.svg)]()
[![Language](https://img.shields.io/badge/Language-C%2B%2B17-00599C.svg)]()
[![Version](https://img.shields.io/badge/Version-1.2.0-green.svg)](CHANGELOG.md)

A native C++ ASI plugin for **Red Dead Redemption 2** (re-engineered, rewritten, and updated for game versions 1.0.1491.50+).

**Author**: Abu Sayeed Shafee  
**GitHub**: [https://github.com/StoicBliss](https://github.com/StoicBliss)

---

## Features

- **Hitch a Ride with Horseback Riders**:
  - Aim / target an NPC on horseback or stand nearby and press **G**.
  - Arthur / John climbs onto the passenger saddle behind the NPC.
  - The NPC companion and horse wander smoothly around the surrounding region.
  - Non-temporary events are blocked so the NPC will not panic or flee during your ride.
  - When you dismount, event blocking and the NPC's original relationship group are cleanly restored.

- **Interactive Speed & Pacing Controls**:
  - While riding as a passenger, tap **W** / **Shift** (or Controller **A** / Left Stick Up) to whistle/urge the driver to speed up.
  - Tap **S** (or Controller Left Stick Down) to ask the driver to slow down.
  - Supports 4 pacing tiers: **Stroll** (scenic walk), **Trot** (default cruise), **Canter** (brisk speed), and **Gallop** (fast hurry).
  - Authentic Arthur/John speech callouts, horse whistling, and driver verbal reactions.
  - Your companion escort horse automatically adjusts its follow pace to stay right with you.

- **Ride as Passenger in Wagons, Carriages, and Coaches**:
  - Aim / target an NPC driving a cart, coach, or wagon and press **G**.
  - The driver halts, and Arthur climbs into an available passenger seat.
  - Open carts (such as `CART02`) seat the player immediately into the rear seat.
  - The driver navigates and wanders along roads at natural cruise speeds.
  - Full capacity check: Displays *"No Free Seats!"* if the carriage is full.
  - When you exit the vehicle, the driver resumes normal behavior.

- **Full Configuration & Quality-of-Life**:
  - Customizable interaction key (default: `G`).
  - Proximity interaction support: Ride with NPCs without having to draw weapons and scare civilians.
  - Configurable driving speed and wander radius.
  - Built with modern C++17, native ScriptHook RDR2 SDK, and fiber-safe execution.

## Installation

1. Install **ScriptHook RDR2** (`ScriptHookRDR2.dll` and `dinput8.dll`) into your root Red Dead Redemption 2 game folder.
2. Copy `RideWithNPC.asi` and `RideWithNPC.ini` into your root game directory:
   ```
   <Red Dead Redemption 2 Game Folder>\RideWithNPC.asi
   <Red Dead Redemption 2 Game Folder>\RideWithNPC.ini
   ```

## Controls & Usage

- **Hitch a Ride**: Aim at any passing horse rider or wagon driver (or look at them from close range if `AllowWithoutAiming = true`) and press **G**.
- **Speed Up / Urge Driver**: While riding as passenger, tap **W** or **Shift** (or Controller **A** / Left Stick Up) to increase speed (Trot -> Canter -> Gallop).
- **Slow Down / Ease Up**: While riding as passenger, tap **S** (or Controller Left Stick Down) to reduce speed (Gallop -> Canter -> Trot -> Stroll).
- **Dismount / Exit**: Press your normal dismount / exit vehicle key (`F` or controller equivalent) at any time.

## Configuration (`RideWithNPC.ini`)

```ini
; ====================================================================
; Ride With NPC - Red Dead Redemption 2 Configuration
; Author: Abu Sayeed Shafee (https://github.com/StoicBliss)
; ====================================================================

[Controls]
; Key to interact / hitch a ride with NPC (Virtual Key code or single character)
Key = G

; If true, you can also press the interaction key when looking at an NPC on horseback or in a wagon
; within interaction distance without needing to aim a weapon first
AllowWithoutAiming = true

; Distance in meters to detect NPC if not aiming
InteractionDistance = 6.0

[Pacing]
; Enable interactive speed & pacing controls while riding as passenger
EnablePacingControls = true

; Key to ask driver to speed up (trot -> canter -> gallop)
SpeedUpKey = W

; Key to ask driver to slow down (gallop -> canter -> trot -> stroll)
SlowDownKey = S

; Also allow Left Shift key to speed up / urge horses
AllowShiftToSpeedUp = true

; Wagon / Coach cruising speeds (meters per second)
SpeedStroll = 4.0
SpeedTrot = 9.0
SpeedCanter = 14.0
SpeedGallop = 20.0

[Behavior]
; Default cruising speed for wagons / coaches while wandering (default: 9.0)
DriveSpeed = 9.0

; Wander radius around rider's location for horses (default: 200.0)
WanderRadius = 200.0

[UI]
; Display on-screen notifications ("No Free Seats!", etc.)
ShowOnScreenText = true

[Debug]
; Enable debug logging to RideWithNPC.log
DebugLog = false
```

## Download & Releases

Download the latest compiled release from [GitHub Releases](https://github.com/StoicBliss/RDR2-RideWithNPC/releases/latest).

Each release includes:
- `RideWithNPC.asi` (native 64-bit ASI plugin)
- `RideWithNPC.ini` (default configuration)
- `RideWithNPC_RDR2_ASI_Release.zip` (complete release archive)
## Credits & License

- **Author & Developer**: Abu Sayeed Shafee ([StoicBliss](https://github.com/StoicBliss))
- Built with Alexander Blade's ScriptHook RDR2 SDK
