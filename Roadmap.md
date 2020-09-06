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
   - [ ] If short range (melee): Direct Feather Blast
   - [ ] If long Range: Shoot feather "orb" that moves forward doing damage until hit.

- Phase 2 - Bombing Runs
   - [ ] Disappear for x seconds, drop bombs that explode after y seconds
   - [ ] Then repeat ground combat for z seconds
 
- Phase 3 - Spawn Eggs
   - [ ] Throw eggs in sets of x (that spawn mini adds after y seconds)
   - [ ] Wind that knockbacks and damages
   - [ ] Ground combat for y seconds
   - [ ] Repeat 

- Phase 4 - Finale
   - [ ] Disappear for x seconds, drop combination of eggs and bombs
   - [ ] Then repeat ground combat for z seconds
   - [ ] Repeat
 
# Phase 4 - Tech Demo
- [ ] - 3 back to back interesting fights

# Later
- [ ] Help
- [ ] Polish issues
- [ ] UX to see next X actions?
- [ ] Move as much as reasonable to resources files?
- [ ] Advanced Interactions (Tooltips)
- [ ] Playtesting
- [ ] Multi target/multi-shot