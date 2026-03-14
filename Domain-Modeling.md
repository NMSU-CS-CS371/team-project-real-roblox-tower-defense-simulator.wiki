# DOMAIN MODEL 
**![tower_defense_domain_model (1)](https://github.com/user-attachments/assets/76a09802-d545-4aca-9cf9-6e8f169ad363)**


## Problem Domain Description

The core domain of our tower defense game centers on the interplay between **enemies** trying
to reach the end of a path and **towers** (placed characters) trying to stop them.

A **Game** ties together a **Map** and one or more **Players**. The Map defines the physical
space: it contains one or more **Paths** (sequences of waypoints enemies must follow) and a
collection of **Placement Zones** (the tiles where players can position towers).

A Game is divided into sequential **Rounds**, each specifying how many enemies spawn and at
what interval. **Characters** are the central entities in the game — they generalize into two
subtypes: **Towers** (placed by the player to defend) and **Enemies** (spawned by the system
to attack). Towers have combat stats (damage, range, speed) and a set of **Abilities**. Enemies
have health, speed, a reward value, and a position along the path they are currently traversing.

Players own and place Towers onto Placement Zones. Enemies follow a Path. Towers attack
Enemies when enemies enter their range. When an enemy's health reaches zero, it is removed
and the player is rewarded currency. When an enemy completes the Path, the player loses a life.



# NON-FUNCTIONAL REQUIREMENTS

## 1. Hardware and External Software Requirements

The game runs entirely within the Roblox platform and requires no hardware beyond what Roblox
itself supports. Players need a device capable of running Roblox (PC, Mac, tablet, or console)
with a stable internet connection. No high-performance gaming hardware is required — the game
is designed to run at acceptable frame rates on mid-range devices. Roblox Studio is required for
development; no additional software installations are needed by end users.

## 2. SECURITY

Because the game runs on Roblox, Roblox's built-in authentication and account management
handles player identity. The game does not store any sensitive personal data outside of what
Roblox already manages. In-game currency and player state should be validated server-side using
Roblox's RemoteEvents and RemoteFunctions to prevent client-side manipulation or exploiting.
All gameplay-critical logic (damage calculation, currency deduction, enemy health) runs on the
server, not the client, to minimize the attack surface for cheating.

## 3. PERFORMANCE

The game should maintain a consistent frame rate of at least 30 FPS during normal gameplay on
mid-range hardware. Wave transitions and map loading should complete in under 3 seconds.
Enemy pathfinding and tower targeting should not cause noticeable lag spikes even during large
waves. The game should support at least 2 simultaneous players in cooperative mode without
performance degradation.

## 4. USABILITLITY

The game targets players already familiar with Roblox, so standard Roblox controls are assumed.
The placement UI, enemy health bars, currency display, and round counter must be immediately
readable without instruction. New players should be able to understand the core loop — place
towers, survive waves, earn currency — within one round of play. Advanced mechanics (ability
timing, upgrade paths, map strategy) may require more experience but should still be discoverable
through normal gameplay. There is no need for a separate beginner/advanced mode.

## 5. RELIABILITY

The game should not crash or freeze under normal gameplay conditions. In the event of a Roblox
server interruption, the game gracefully ends the session with an appropriate message rather
than leaving the player in a broken state. Enemy and tower behavior should be deterministic and
consistent across all rounds — no enemy should get stuck on the path or a tower stop attacking
due to a logic error. DataStore saves (if used for persistent currency or unlocks) should handle
write failures gracefully without corrupting player data.




# SOFTWARE DESIGN
## Overview

The system is built in Roblox Studio using Lua/Luau. The architecture separates all
gameplay-critical logic onto the server (using Scripts) and all UI/input handling onto the
client (using LocalScripts), communicating through RemoteEvents and RemoteFunctions.

## Major Classes / Modules

**GameManager** — Singleton. Controls the overall game state: starts/ends rounds, tracks lives
and currency, triggers win/lose conditions. All other systems report to GameManager.

**RoundManager** — Handles spawning enemies at defined intervals per round. Reads round
configuration data (enemy count, types, spawn delay) and instantiates Enemy objects.

**EnemyController** — Attached to each enemy instance. Manages pathfinding along waypoints,
health tracking, and death/escape logic. When health reaches zero, fires a reward event to
GameManager. When the final waypoint is reached, fires a life-loss event.

**TowerController** — Attached to each placed tower. Handles target acquisition (nearest enemy
in range), attack timing, and ability activation. Reads tower stat data from a central config.

**PlacementManager** — Server-side module that validates and processes placement requests.
Confirms the selected zone is unoccupied, the player has sufficient currency, and then spawns
the tower and deducts currency.

**UIController** (LocalScript) — Manages all HUD elements: currency display, lives counter,
round number, placement menu, and stat cards. Listens for server events to update values.

**MapLoader** — Loads the selected map's path waypoints and placement zone positions at game
start. Provides waypoint arrays to EnemyController and zone data to PlacementManager.

## Control Flow

The game is event-driven. GameManager fires round-start and round-end events. RoundManager
listens for round-start to begin spawning. EnemyController fires events on death or escape.
TowerController runs on a heartbeat loop checking for enemies in range. Client inputs (place
tower, start wave) are sent via RemoteFunctions to server-side handlers for validation and
execution — no gameplay logic runs on the client.

## UML CLASS DIAGRAM 

---

# Verification and Validation

## Verification

Verification confirms that individual components work as intended. Our primary verification
strategy is unit and integration testing using Roblox's TestService and, where applicable,
external Lua test runners.

Key areas tested:
- **EnemyController**: confirm health decreases correctly on damage, confirm death event fires
  at zero health, confirm reward value is correct per enemy type.
- **PlacementManager**: confirm placement is rejected on occupied zones, confirm currency
  deduction is correct, confirm placement succeeds only with sufficient currency.
- **RoundManager**: confirm enemy counts per round match configuration, confirm spawn intervals
  are respected.
- **GameManager**: confirm life deduction on enemy escape, confirm game-over triggers at zero
  lives, confirm victory triggers after final round is cleared.

Where possible, we will include JUnit-style tests using a Lua testing framework and embed
screenshots of passing test runs below.

## Validation

Validation confirms the product meets user needs. Our validation approach includes:

**Playtesting sessions**: Team members play through full game runs and record observations on
usability, clarity of UI, difficulty balance, and overall enjoyment. Findings are logged after
each sprint demo.

**Acceptance test execution**: Each user story has a defined acceptance test. These are run
against the current build at the end of each sprint. Results (pass/fail) are recorded here
and linked to the relevant sprint.

**End-user feedback**: Where possible, we will have a small group of external Roblox players
test the game and provide feedback on intuitiveness, fun factor, and any confusing elements.

## Code Coverage

If JaCoCo-compatible tooling is available for our Lua codebase, we will run coverage analysis
and embed the results here. At minimum, we will document which modules have associated tests
and the percentage of gameplay paths covered by our acceptance test suite.
