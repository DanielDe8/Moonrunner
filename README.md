# Moonrunner

A 2D resource-mining game made in Godot for the Haven 2026 Game Jam. Drive a rover across a procedurally generated surface, mine ore and scrap, upgrade your rover, and repair the rocket.

[Play in browser](https://byte18.itch.io/moonrunner) · [Downloads](https://byte18.itch.io/moonrunner)

![Godot 4.7](https://img.shields.io/badge/Godot%204.7-202020?style=flat-square&logo=godotengine&logoColor=white)
![GDScript](https://img.shields.io/badge/GDScript-202020?style=flat-square)
![Haven 2026 Game Jam](https://img.shields.io/badge/Haven%202026-Game%20Jam-202020?style=flat-square)

## Gameplay

- Mine red ore and scrap from deposits scattered across the surface by holding `M` near them.
- Battery drains outside the camp — faster while moving or mining. Recharge in the camp's charging zone; at 0% the rover respawns at camp with a full battery.
- Spend resources at the camp crafting area on two upgrades, or at the rocket to repair it and finish the run.
- `R` warps the rover back along the last 3 seconds of its trail for 10 battery.

### Upgrades and goal

| Action | Where | Cost | Effect |
| --- | --- | --- | --- |
| Upgraded battery (`1`) | Camp crafting area | 5 scrap, 15 red ore | +50 max battery |
| Bigger light (`2`) | Camp crafting area | 20 scrap, 10 red ore | Wider rover light |
| Fix rocket | Rocket | 100 scrap, 20 red ore | Repairs the rocket and ends the run |

Press `Enter` to confirm a craft or repair once you have enough resources.

## Controls

| Action | Input |
| --- | --- |
| Move | `WASD` or arrow keys |
| Mine | Hold `M` |
| Warp back | `R` |
| Select upgrade | `1` (battery) or `2` (light) in the camp crafting area |
| Confirm | `Enter` |
| Zoom | Mouse wheel, `+` or `-` |

## Run locally

The project targets Godot 4.7 (see `project.godot`).

1. Open the repository folder in Godot.
2. Press `F5`, or run the main scene `Objects/loadscreen.tscn`; the **Go** button loads `Scenes/Main.tscn`.
3. Or from a terminal with Godot on your `PATH`:

```sh
godot --path .
```

Export presets for Linux, Windows, macOS, and Web are included in `export_presets.cfg`.

## Project layout

| Path | Contents |
| --- | --- |
| `Objects/loadscreen.tscn`, `Objects/loadscreen.gd` | Title screen and start button |
| `Scenes/Main.tscn` | Main gameplay scene |
| `Scripts/` | Gameplay scripts (`main.gd`, `player.gd`, `collectable.gd`, …) |
| `silo_manager.gd`, `silo_scrap_manager.gd` | Resource silo fill visuals |
| `Objects/` | Player, camp, rocket, ore, and silo scenes |
| `Assets/` | Sprites, tiles, audio, and fonts |
| `export_presets.cfg` | Export configuration for desktop and web builds |

## Credits

- Built by [DanielDe8](https://github.com/DanielDe8), [MatejKurka](https://github.com/MatejKurka), and [SimpleCarrot42](https://github.com/SimpleCarrot42).
- Sound effects from [Kenney](https://kenney.nl/); additional audio is in `Assets/Audio/`.
- Font: Pixel12x10 by Corne2Plum3, SIL Open Font License 1.1 (`Assets/OFL.txt`).

There is no license file in this repository.
