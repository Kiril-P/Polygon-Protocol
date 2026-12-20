# Polygon Protocol

You start as a circle with no gun. Your first upgrade turns you into a triangle that fires in three directions. Every new corner adds another stream of shots.

**[Play on itch.io](https://kirilp.itch.io/polygon-protocol)** · [Watch the trailer](https://youtu.be/puj--GcC26g) · [Run in Godot](#run-in-godot)

[![A triangle fires three blue beams through a swarm of pink squares as Chain Reaction activates.](docs/media/hero.gif)](https://youtu.be/puj--GcC26g)

I built the first version over a weekend for [Mini Jam 202](https://itch.io/jam/mini-jam-202-power-up/rate/4203652). It placed **7th for enjoyment** and **11th overall**. I kept going. There are four bosses now, a daily run, and a tree of starting shapes.

## Your first run

**Dash into the swarm.** You’re invulnerable mid-dash. Line up several enemies, go straight through them and leave yourself enough energy to get back out.

![The starting circle evolves into a triangle, square, pentagon and hexagon.](docs/media/itch/evolution-strip.png)

**Pick a build.** The guided run gives you the triangle early. On later runs the circle evolves at level 4. Take Recoil Matrix to bounce shots between enemies, or Prismatic Beam to trade bullets for continuous lasers.

![The level-up screen offers Recoil Matrix, Quick Reflow and Prismatic Beam.](docs/media/evolution-select.png)

**Watch for hearts.** Fortress arrives at 1:20 on the wave clock. Your shots can wear it down, but the finishing blow has to come from dashing through an exposed heart.

At 6:00 you get a choice. Fight Fortress and Pulsar together to continue toward Singularity and Prism, or take **Endless** for a 25% bonus to score and shards with no more bosses.

## What carries over

Spend Quantum Shards in the **Evolution Vault**. Spark starts as a triangle with one fewer heart. Bastion starts as a square that hits 20% harder but moves 15% slower.

Before a run, pick **Protocols** to raise the stakes. Swarm adds 40% more enemies and cuts their health by 25%. The **Daily Protocol** picks two modifiers for everyone each day and has its own leaderboard.

## Controls

| | Keyboard / mouse | Gamepad | Touch |
| --- | --- | --- | --- |
| Move | `WASD` or mouse movement | Left stick or D-pad | Drag anywhere on the left side |
| Dash | `Space` or left click | `RT`, `RB` or `X` | Hold the dash button |
| Pause | `Esc` | `Start` or `B` | Pause button |

Keys can be rebound, and glow, screen shake, reduced flash, colour palette, HUD size, vibration and touch controls (Auto / On / Off) live in the accessibility menu. Tutorial toggle, audio and difficulty are in the in-game options menu. Touch controls show up on their own the first time you touch the screen.

## Run in Godot

Open [project.godot](project.godot) in **Godot 4.5** and press **F5**. The [itch.io release](https://kirilp.itch.io/polygon-protocol) also runs in the browser and has Windows and macOS downloads.

The scripts default to the macOS Godot app. If your executable is elsewhere, set `GODOT` to its path. Run these commands from the repository root:

```sh
tools/run.sh                      # launch the game
tools/test.sh                     # headless checks on macOS
tools/web/build.sh                # export with the Godot web templates installed
tools/web/serve.sh                # serve the export at http://localhost:8000
```

On other platforms, run `godot --headless --path . res://tests/run_tests.tscn`. The headless suite uses [its own scene](tests/run_tests.tscn) and leaves your save and the online boards alone. For a closer look at the code:

- [Player controller](scripts/player_controller.gd) handles movement, evolution and firing angles. [Starting shapes](scripts/shapes.gd) define the trade-offs.
- [Spawner](scripts/spawner.gd) sets the encounter schedule. The four [bosses](scripts/boss_table.gd) share [heart and phase logic](scripts/boss_base.gd).
- [The protocol system](scripts/protocols.gd) turns the UTC date into the daily challenge. [Audio tools](tools/audio/) generate the music and sound effects.

## Privacy and run data

When a run ends, the game can send one small anonymous record to the SilentWolf board `telemetry_v1`: the protocols picked, the upgrades taken in order, what killed you, and headline numbers (time, level, kills, combo, starting shape, platform). It contains no player name, no player id and no install id. Turn it off with **Accessibility > Share anonymous run data**. Editor and debug runs never send anything. The same record is appended to `user://telemetry.jsonl` on your machine (last 100 runs); summarise it with `python3 tools/telemetry/report.py path/to/telemetry.jsonl`, or read the live board with `python3 tools/telemetry/report.py --remote`.

## Credits

[MIT license](LICENSE) · [Credits and third-party assets](CREDITS.md), including the Kenney packs and the SilentWolf leaderboard plugin.
