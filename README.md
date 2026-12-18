# energy-escape-
Godot 4.7.2 3D first-person escape game prototype

## Game concept
**Energy Escape** is a single-player 3D first-person escape/platformer game built with Godot 4.7.2 and GDScript. The player explores a laboratory across five zones to collect five energy cells, restore power, and escape through the airlock as fast as possible.

## Current progress
- [x] First-person movement (`WASD`), mouse look, jumping (`Space`), sprinting (`Shift`), and `move_and_slide()` collision handling (`scripts/player.gd`)
- [x] Energy cell collection (`E`) with `Area3D` interaction zones, floating animation, and automatic doors for the first four zones (`scripts/cell.gd`, `scripts/door.gd`)
- [x] Five playable laboratory zones generated procedurally from `maze()` in `scripts/level.gd`: Starting room, Corridor, Moving platforms, Maze, and Reactor
- [x] Moving platforms (`AnimatableBody3D` + cosine cycle) with smooth slowdown at edges (`scripts/platform.gd`)
- [x] Checkpoints (green lines), hazard respawn (`respawn()` keeping collected cells), timer with pause (`Esc`), music toggle (`M`), and exit lock/win screen (`scripts/main.gd`, `scripts/ui.gd`)
- [ ] Playtesting with a brand-new player (partial: automated run completed in 2 min 00.76 s along the known route, and camera movement was checked graphically, but no blind first-time player timing yet)
- [ ] Additional laboratory levels or difficulty modes (only 1 complete 5-zone escape level is implemented)
- [ ] Persistent save / best-time leaderboard (progress is stored only for the current attempt)

## Prototype screenshots
<img width="1682" height="961" alt="Screenshot 2026-12-18 at 17 08 37" src="https://github.com/user-attachments/assets/f41158d6-4709-4515-8cbf-956469583d27" />
*I’m overcoming obstacles (maze,laser) and I couldn't take a picture without pausing the game

<img width="1692" height="959" alt="Screenshot 2026-12-18 at 17 06 52" src="https://github.com/user-attachments/assets/7dd6c4cf-6632-4363-be62-c40142e89397" />
*Starting screen of the game

## How one feature works
- **File path:** `scripts/main.gd` (with exit check) and `scripts/player.gd` (movement constants `WALK`, `RUN`, `JUMP`)
- **Function / Component:** `interact()` in `scripts/main.gd` (paired with `Area3D` interaction zones)
- **Trigger:** Pressing `E` (`use` input action) while standing inside the interaction zone near an energy cell or the final exit door.
- **How it works:** When near a cell, the `Area3D` detects the player, removes the cell on press, increments the cell counter (`count`), and triggers `AnimationPlayer` to lift the corresponding door (with its `CollisionShape3D`). At the exit, the condition `near_exit and count == 5` verifies that the player is at the airlock and has collected all five cells before allowing the final door to open.
- **What the player sees:** An interaction prompt appears when approaching a pedestal; after pressing `E`, the glowing cyan cell disappears, the counter updates, the door rises smoothly, and escaping through the final airlock records and displays the completion time.
- **Predicted change:** Changing the condition from `near_exit and count == 5` to `near_exit and count == 3` would allow players to open the final exit and finish the game after collecting only three energy cells, bypassing the last two zones.
›
## Semester 2 roadmap
| Feature | Description | Priority |
| :--- | :--- | :--- |
| New player playtesting | Run timed playtests with first-time players to verify the 3–5 minute target and improve wall signs/hints | High |
| Best-time leaderboard | Save personal best escape times across sessions instead of resetting after each attempt | High |
| Additional laboratory levels | Add a several level or alternative maze layouts for higher replayability | Medium |
| Difficulty & speedrun mode | Add a speedrun HUD split timer per zone and optional harder hazard timings | Medium |
| Visual & audio polish | Replace primitive geometry with custom 3D models and add more ambient laboratory sounds | Low |
