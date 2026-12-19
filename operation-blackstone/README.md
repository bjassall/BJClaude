# Operation Blackstone — vertical slice (first draft v0.1)

A playable five-room slice of the game described in *Operation Blackstone — Business, game design and IT requirements* (working draft v0.1, 19 Dec 2026).

**Play:** open `index.html` in any modern browser. No install, no server, no accounts.

## What is in this draft

| Brief item | Status in v0.1 |
|---|---|
| FR01–FR07 movement, jump, ladders and ropes, damage, collectables, health/energy, doors/switches/machinery | Done |
| FR08 inventory and equipment | Done (inventory screen, mission items, jump boots) |
| FR09 special temporary ability | Done (jump boots, 25 s, in a secret room) |
| Rooms | 5 of the 30–50 target, one per zone: rooftop, tower, main building, engineering, command centre |
| Hidden passages, moving platforms, lifts, locked doors, gates, hazards, room-specific enemies | Done |
| Lives, health, energy drain, fall damage, scoring, 3 difficulties, checkpoints | Done |
| Win condition: collect 3 items, override terminal, escape against the clock | Done |
| UI: HUD, main menu, new/continue, difficulty, map, inventory, pause, settings, high scores, game over, mission complete | Done |
| Audio: synthesised SFX and per-zone adaptive music, separate volume controls | Done |
| Local saves (autosave on every room change, pickup and checkpoint) | Done |
| Remappable keys, gamepad, touch buttons | Done |
| Graphics: layered parallax, dynamic lighting, 2.5D extruded tiles, rain, wind, steam, sparks | Done, procedurally drawn (no external art) |

## Deliberate deviations from the brief

- **Engine:** built as a web-first single HTML file (plain JavaScript and Canvas), not Godot. It is instantly shareable for playtesting and costs nothing to host. Treat this as the validation prototype; make the Godot/Phaser decision after playtesting.
- **Art:** everything is drawn in code. This keeps IP clean (BR08) and lets the slice exist before an art budget. Final art is phase 3.

## Expansion

Rooms are data. Add an entry to `ROOMS` in `index.html` (a 32×18 character map plus exits) and the engine picks it up. The legend is in the comment above `ROOMS`.
