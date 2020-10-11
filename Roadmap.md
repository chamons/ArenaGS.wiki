# Phase 0 - Draw Needed Stuff
- [x] Basic UI (Screen, Font, Icons, Sprites, Basic Animations)
- [x] Basic Interactions (Keyboard & Mouse, modal target selection)
   - Usher trait for Scenes (Scenes have an usher that gets KB/Mouse events and overlay drawing)

# Phase 1 - Physics
- [x] Map
   - Need overlay showing what areas are valid for walking for each image (?).
- [x] Movement (only so many valid spots)
   - With animation, not as crow flies.
- [x] Time (CT?)
- [x] Super Basic AI (Random move)

# Phase 2 - Make it more real
- [x] Skills
- [x] Cool down, ammo
- [x] Delayed "don't stand there"
- [x] Some super basic stats
- [x] Serialization (Save/Load)

# Phase 3 - Content
- [x] Temperature System
   - [x] Temperature Frost
- [x] Status Effect System (and UI)
- [x] Character overlays
- [x] UI to show enemy info in side bar (All stats + status) 
- [x] Enemies with multiple phases of behavior
- [x] Shoot & Move
- [x] Knockback
- [x] Show damage in log

## GS Skills
- [x] Rework multiple skills to substitute at ammo switch, not use
- [x] Aimed shot [easy]
- [x] Triple shot [easy]
- [x] Shoot and move [moderate]
- [x] Atune ammo [hard]
- [x] Utility skill (with "Adrenaline" resource) [medium]
- [x] Bullets [very_hard]
   
## Bird Phases
- Phase 1 - Ground Combat
   - [x] If short range (melee): Direct Feather Blast
   - [x] If long Range: Shoot feather "orb" that moves forward doing damage until hit.

- Phase 2 - Bombing Runs
   - [x] Disappear for x seconds, drop bombs that explode after y seconds
   - [x] Then repeat ground combat for z seconds
 
- Phase 3 - Spawn Eggs
   - [x] Throw eggs in sets of x (that spawn mini adds after y seconds)
   - [x] Wind that knockbacks and damages
   - [x] Ground combat for y seconds

- Phase 4 - Finale
   - [x] Disappear for x seconds, drop combination of eggs and bombs
   - [x] Then repeat ground combat for z seconds
 
# Phase 4 - Tech Demo
- [x] - Enough UX to be enjoyable
- [x] - Balance bird fight
- [x] - 3 back to back interesting fights

# Phase 5 - 'Release Stuff' for Friends and Family Demo
- [x] Move to UI Art
- [x] [Help or Tutorial](https://github.com/chamons/ArenaGS/issues/219)
- [x] [Tooltip System](https://github.com/chamons/ArenaGS/issues/219)
- [x] Long health bar for boss
- [x] Remove cheat keys to debug builds
- [x] Test crash reporting on other machines
- [x] Make multi square explosions show other squares somehow
- [x] Fix stage 3 bird hatching
- [x] Show icons on overlay for regen / armor / other things?
- [x] Teach AI to not walk into their own explosions
- [x] Test Full screen on macOS (https://github.com/chamons/ArenaGS/issues/231)
- [x] Make golem always first difficulty fight, then bird, then random?

# Now tracked in: https://github.com/chamons/ArenaGS/projects/1