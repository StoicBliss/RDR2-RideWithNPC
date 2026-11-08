# Changelog - RideWithNPC.asi for Red Dead Redemption 2

All notable changes to this project will be documented in this file.

## [1.2.1] - 2026-11-08

### Fixed
- **Speed & Pacing Actually Modifying Movement**:
  - **Draft Horse Gait Control**: Added `VEHICLE::_GET_PED_IN_DRAFT_HARNESS` to update all harnessed horses pulling carriages/wagons. Sets their `SET_PED_MAX_MOVE_BLEND_RATIO`, `SET_PED_DESIRED_MOVE_BLEND_RATIO`, and `SET_PED_MOVE_RATE_OVERRIDE` so the draft team physically breaks into a walk, trot, canter, or gallop.
  - **Max Cruise Speed Limits**: Applied `TASK::SET_DRIVE_TASK_MAX_CRUISE_SPEED` alongside cruise speed so the engine does not clamp the vehicle to vanilla ambient wander limits.
  - **In-Place Gait Adjustment**: Removed task re-issuance (`TASK_WANDER_IN_AREA` was resetting the horse/rider to an ambient standstill/walk on every key tap).
  - **Persistent Pace Enforcement**: Added continuous 100ms gait maintenance loop so game engine AI cannot revert desired speed back to default walk during travel.
  - **Physical Forward Impulse**: Applied `VEHICLE::SET_VEHICLE_FORWARD_SPEED` on user key tap to immediately initiate acceleration or braking into the chosen pacing tier.

## [1.2.0] - 2026-11-08

### Added
- **Speed & Pacing Controls (Trot / Canter / Gallop / Stroll)**:
  - Dynamic 4-tier pacing system for both wagon passengers and horseback riders:
    - **Stroll (Slow)**: Leisurely scenic walking stroll (4.0 m/s / walking gait).
    - **Trot (Normal)**: Default comfortable cruising speed (9.0 m/s / standard trot).
    - **Canter (Brisk)**: Fast travel through the countryside (14.0 m/s / brisk canter).
    - **Gallop (Fast)**: Maximum urgency gallop (20.0 m/s / full speed gallop).
  - **Intuitive Keyboard & Controller Controls**:
    - Tap <kbd>W</kbd> or <kbd>Shift</kbd> (or Controller <kbd>A</kbd> / Left Stick Up) to whistle/yell and urge the driver to speed up.
    - Tap <kbd>S</kbd> (or Controller Left Stick Down) to ask the driver to ease up and slow down.
  - **Immersive Speech & Animation Feedback**:
    - Arthur/John performs native whistling (`TASK_WHISTLE_ANIM`) and shouts urging voice lines (`PlayPedSpeech`).
    - NPC drivers verbally acknowledge and yell commands to their draft team ("HYAH!", "WHOA!", "EASY!").
    - Native on-screen Western objective alerts display current pace changes (`"Pace: Trot"`, `"Pace: Gallop"`, etc.).
  - **Escort Horse Convoy Synchronisation**:
    - Your following horse dynamically matches your caravan's pacing tier so it stays closely behind without lagging.
  - **Full INI Customization**:
    - Customizable speed values (`SpeedStroll`, `SpeedTrot`, `SpeedCanter`, `SpeedGallop`) and input bindings in `RideWithNPC.ini`.

## [1.1.1] - 2026-11-08

### Fixed
- **Waypoint Navigation Not Moving**:
  - Waypoint height resolution: `MAP::_GET_WAYPOINT_COORDS` returns `Z = 0.0f` (underground). Added `GetSafeWaypointCoords()` using `MISC::GET_GROUND_Z_FOR_3D_COORD` to sample true world surface altitude so pathfinding nodes can connect.
  - Horse travel: Replaced on-foot `TASK_FOLLOW_NAV_MESH_TO_COORD` with `TASK_GO_TO_COORD_ANY_MEANS`, allowing mounted NPCs to ride to destination coordinates properly.
  - Vehicle travel: Fixed `drivingStyle` in `TASK_VEHICLE_DRIVE_TO_COORD` (was passed as `0`, which halted the vehicle). Now correctly applies standard road navigation style `786603`.
  - Cleared temporary boarding freeze/pause tasks before applying navigation tasks so the driver/rider immediately moves.
- **NPC Stood Still After Player Dismount / Exit**:
  - Added full release pipeline on dismount/exit: clears active tasks (`CLEAR_PED_TASKS`), restores default relationship group hash, unblocks events, commands ambient wandering (`TASK_WANDER_IN_AREA` for horse riders, `TASK_VEHICLE_DRIVE_WANDER` for wagon drivers, and `TASK_WANDER_STANDARD` for horses).
  - Applied `PED::SET_PED_KEEP_TASK` and released script ownership via `ENTITY::SET_PED_AS_NO_LONGER_NEEDED` and `ENTITY::SET_VEHICLE_AS_NO_LONGER_NEEDED` so ambient AI resumes smoothly without freezing in place.
- **Fatal Native Invoker Crash / Game Freeze on Right Click + G**:
  - Corrected native hash for `ENTITY::IS_ENTITY_DEAD` from invalid `0x7D5700C742C3D45C` to the valid RDR2 hash `0x7D5B1F88E7504BBA`. Previously caused an immediate `Failed to find cmd for native` unhandled invoker abort upon pressing `G`.
  - Fixed vehicle driver resolution by replacing non-existent `0x2963B5C1637E8A27` with verified `VEHICLE::GET_PED_IN_VEHICLE_SEAT(vehicle, -1)` (`0xBB40DD2270B65366`).
  - Fixed vehicle model check by using `ENTITY::GET_ENTITY_MODEL` (`0xDA76A9F39210D365`) instead of non-existent `0x0045A54EC7A22455`.
  - Fixed player horse escort resolution using `PED::_GET_LAST_MOUNT` (`0x4C8B59171957BCF7`) and `PED::GET_MOUNT` (`0xE7E11B8DCBED1058`).
  - Fixed mount seat check (`_IS_MOUNT_SEAT_FREE`) to check passenger seat `1` instead of driver seat `0` (which is already occupied by the NPC).

## [1.1.0] - 2026-11-08

### Added
- **Immersive Destination & Waypoint Navigation**:
  - Automatically detects map waypoints (`MAP::IS_WAYPOINT_ACTIVE` & `MAP::_GET_WAYPOINT_COORDS`).
  - Drivers and horse companions navigate along roads directly to your marked GPS destination using `TASK_VEHICLE_DRIVE_TO_COORD` and `TASK_FOLLOW_NAV_MESH_TO_COORD`.
  - Dynamic route re-calculation if a new waypoint is placed or cleared during travel.
  - Native Western on-screen alerts: *"Traveling to waypoint destination..."* and *"Arrived at destination."*
- **Personal Horse Escort (Whistle Convoy)**:
  - Arthur/John's primary horse (`PLAYER::_GET_ACTIVE_HORSE_FOR_PLAYER`) automatically trots behind the carriage or horse as an escort convoy (`TASK_FOLLOW_TO_OFFSET_OF_ENTITY`).
  - Your horse and saddle weapons are never stranded miles away across the frontier.
  - Follow tasks smoothly clear and restore normal companion behavior upon dismount.

### Fixed
- **Freeze on Mark / Aim & Interaction (G Key)**:
  - Resolved fatal freeze caused by unchecked entity type dereferencing.
  - Added strict `ENTITY::IS_ENTITY_A_PED` and `ENTITY::IS_ENTITY_A_VEHICLE` validation before invoking ped or vehicle natives.
  - Added full multi-target resolution (`ResolveRideableTarget`): player can now aim at or look at the rider, horse (`_GET_RIDER_OF_MOUNT`), driver, or the wagon itself (`GET_DRIVER_OF_VEHICLE`).
  - Fixed parameter count for `TASK_WANDER_IN_AREA` to exact 7-parameter signature.
  - Replaced debug text calls with native `UILOG` objective banner notifications.

## [1.0.0] - 2026-11-08

### Added
- **Complete Native ASI Re-architecture**:
  - Re-engineered and rewritten from scratch in modern C++17 against the native 64-bit ScriptHookRDR2 SDK.
  - Fully compatible with the current version of Red Dead Redemption 2 (`1.0.1491.50+`).
- **Interactive Horse Passenger System**:
  - Press `G` (customizable) while targeting or standing near an NPC on horseback to mount the horse behind them.
  - Automatically queries `_IS_MOUNT_SEAT_FREE` (`0xAABDE753') to verify passenger seat availability.
  - Sets temporary friendly relationship status (`REL_PLAYER_ALLY`) and caravan decorator flags so the horse accepts the passenger.
  - Blocks non-temporary NPC events (`TASK::SET_BLOCKING_OF_NON_TEMPORARY_EVENTS`) to keep the rider calm and natural while wandering.
  - Restores the NPC's original relationship group and unblocks temporary events upon dismounting.
- **Wagon, Coach, and Carriage Passenger System**:
  - Target or stand near any NPC driving a carriage or cart and press `G`.
  - The driver smoothly slows and halts the vehicle while Arthur/John enters an available seat.
  - Full vehicle seat capacity checks (`VEHICLE::ARE_ANY_VEHICLE_SEATS_FREE`); warns player if vehicle is occupied.
  - Dedicated support for flatbed carts (`CART02`) with direct seating into the rear deck.
  - Driver automatically transitions to cruise wandering (`TASK_VEHICLE_DRIVE_WANDER`) along country roads and town streets.
- **Targeting & Proximity Interaction Modes**:
  - Full support for both Aim/Targeting mode and unarmed line-of-sight proximity raycast detection.
  - Enables boarding without drawing weapons or disturbing nearby townsfolk.
- **Configuration & Settings**:
  - Full INI configuration (`RideWithNPC.ini`) for interaction keys, search radiuses, debug logging, and on-screen alerts.
  - Safe exception-handled native caller architecture with multi-parameter expansion.

