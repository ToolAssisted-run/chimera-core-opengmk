# chimera-core-opengmk

[OpenGMK](https://github.com/OpenGMK/OpenGMK)'s runner for games made with
GameMaker 8.0 and 8.1 as a [Chimera](https://github.com/ToolAssisted-run/chimera)
core, running in miniBox's sandbox. A project is one game: the `.exe` the
player brings, or a `.zip` of the game's folder for a game that loads files from
beside its `.exe` (a Sound folder, for one), and optionally the save data an
earlier session exported. The core carries no game.

- The keyboard and the mouse a GameMaker game reads: 103 keys and buttons, and
  the pointer across the game's window.
- One step of the game is one row of a movie. The game's date starts at a
  setting and runs with the steps, `randomize()` takes its seed from the core's
  own sequence (a setting), and nothing reads the host's clock.
- The picture is drawn by Mesa's llvmpipe inside the core (one baseline x86-64
  CPU on every computer, so the same picture everywhere), the sound mixed by
  OpenGMK's own mixer a step at a time, and the files a game writes (its
  `ini` and text files, and GameMaker's highscore list, which GameMaker keeps in
  the Windows registry) live in the machine: savestates carry them, Export Save
  Data takes them out, a save-data slot puts them back.
- A game's own numbers (room, score, lives, health, the random seed, the
  instance count, the pointer) are a labelled memory domain, "Game State".

Layout: `extern/OpenGMK` (upstream, pinned; clone with `--recursive`),
`patches/` (the series that makes it a step-at-a-time machine), `waterbox/`
(the core, the native reference, the builds and the test script) and
`docs/PLAN.md` (the design and the reasoning behind every decision).

The tests run on a small game this repository makes itself
(`waterbox/tests/mkgame`), so no game is needed or downloaded. Only that test
game has been run: no real GameMaker 8 game has. OpenGMK does not implement
every GameMaker function (`show_message`, for one); a game that calls one stops
with a sentence naming it. Report problems
in [chimera's issues](https://github.com/ToolAssisted-run/chimera/issues).

## Using it in Chimera

Chimera ships no cores and downloads nothing. Download the `.chimeraCore`
package from this repository's
[Releases](https://github.com/ToolAssisted-run/chimera-core-opengmk/releases)
page, or build it, and put it in the `cores` folder beside Chimera's program (or
the folder chosen in Tools > Core Manager... > Change folder...). Tools > Core
Manager... lists the cores in that folder. The same package works on Linux and
on Windows. You bring the game: a game made with GameMaker 8.0 or 8.1, as its
`.exe`, or as a `.zip` of its folder (the core finds the game's `.exe` in it). Games
made with GameMaker Studio or later do not run here.

## Looking around with the mouse

Mouse X and Mouse Y follow where the pointer is over the picture ("WMouse"), which
is what a game played by pointing and clicking needs. A game that looks around
with the mouse (imscared, for one) puts the pointer back in the middle of its
window every frame and turns by how far it is from there. Your real pointer is
never moved, so with WMouse the view keeps turning whenever the pointer rests
anywhere but the exact middle. For such a game, make the two controls follow how
far the mouse moves ("RMouse") instead:

1. With the project open, open Config > Controllers... and click the Analog
   Controls tab.
2. On the Mouse X row (its box reads `WMouse X`), click Bind! (it turns into
   Cancel!) and move the mouse left and right over the window until the box reads
   `RMouse X`. Move it sideways only.
3. On the Mouse Y row, click Bind! and move the mouse up and down until the box
   reads `RMouse Y`.
4. Click Save. Doing steps 2 and 3 again switches back to WMouse.

With RMouse the view turns only while the mouse moves, as in the real game.
Capture Mouse (the middle button) hides the pointer and keeps it on the picture;
from Chimera 16627896 on (issue 703) its movement goes on past the picture's
edges, so a long turn does not stop short. At 100% sensitivity,
120 pixels of movement in one frame is the most a frame counts; the sensitivity
is at the foot of the Analog Controls tab. The choice is kept for this core, so
it applies to every GameMaker game: switch back for a game played by pointing and
clicking. A movie keeps the numbers Mouse X and Mouse Y had on each frame, not
the binding: one recorded with WMouse plays back the same, and while recording
with RMouse a frame with no movement records the middle (4096, 4096).

## Building

`waterbox/build-package.sh -m <miniBox dir> -r <chimera checkout>` builds the
guest Mesa and the core and writes
`<chimera checkout>/build/Cores/opengmk.chimeraCore`. The requirements, the
steps that come before it and the test script are in
[docs/BUILDING.md](docs/BUILDING.md). [AGENTS.md](AGENTS.md) is the short
operating guide for a coding agent.
