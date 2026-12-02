# Building the OpenGMK core

## What you need

- Linux (Ubuntu 24.04 is what CI uses) with `meson`, `ninja-build`,
  `build-essential`, `cmake`, `pkg-config`, `python3`, `bison`, `flex`,
  `python3-mako`, `python3-packaging` (Mesa) and `ffmpeg` (the engine test reads
  its screenshots with it).
- rustup with the nightly toolchain and its `rust-src`:
  `rustup toolchain install nightly --profile minimal -c rust-src`. The guest
  needs `-Z build-std`, so a stable compiler is not enough.
- A Chimera checkout, built (`tools/ci-chimera.sh`), with `git submodule update
  --init --recursive`, and its miniBox built with the C++ guest kit:
  `meson setup build/meson-linux . && meson compile -C build/meson-linux`, and
  the same with `-Dguest_cpp=true` into `build/meson-cpp`, in
  `<chimera>/extern/chimera-common-minibox`.
- This repository cloned with `--recursive` (OpenGMK is a submodule).

## The package

```sh
./waterbox/build-package.sh -m <minibox> -r <chimera>
```

1. `build-llvm.sh native` and `build-llvm.sh guest -m <minibox>` build LLVM
   18.1.8 (pinned by SHA-256; the X86 target only, no threads, static) for the
   host and for the guest; the guest's is built for size. About fifteen
   minutes each on a small machine. `setup-mesa.sh -m <minibox>` builds Mesa
   24.0.9 (pinned by SHA-256) as llvmpipe behind OSMesa, once for the guest
   (`build/mesa/build-guest2`); `setup-mesa.sh -n` builds the host flavor the
   native reference uses. A patch (`mesa-patches/0001`) tells llvmpipe of one
   baseline x86-64 CPU. Mesa takes a few minutes each; CI caches LLVM and
   Mesa (`build/llvm-*`, `build/mesa`, `build/deps`).
2. `apply-patches.sh` applies `patches/` to `extern/OpenGMK`. Idempotent; stops
   on a tree that is partly patched.
3. `build-guest.sh -m <minibox>` runs `cargo +nightly build --release` in
   `waterbox/guest` (a staticlib for the guest target
   `guest/waterbox-guest.json`), then links it with Mesa, miniBox's C++ runtime
   and `guest-syscalls.cpp` into `build/wbx/core.wbx` and runs miniBox's
   `check-wbx.sh` on it. It also fails if the C library's maths reached the
   core: the maths must be the core's own (`guest/src/mathlib.rs`).
4. `build-package.sh` strips it and packs `core.wbx`, `waterbox.config`,
   `file_slots.json`, `default_keybinds.json`, `languages/`, the licences and
   the window kit into `<chimera>/build/Cores/opengmk.chimeraCore`. The package
   is packed deterministically: its SHA-1 is the core's identity.

A package built by hand is stamped `<commit>+local`; CI stamps the commit.

## The test script

`waterbox/run-gate.sh -m <minibox> -r <chimera>` builds what is missing (host
Mesa, the native reference, `run-wbx`, the test game's maker and the game) and
runs the tests. `-n` does not rebuild; `-b` breaks each test on purpose, once,
and a test that still passes is the failure. Logs are in `build/gate/`.

Content: the test game, made by `waterbox/tests/mkgame` from this repository's
own code (a bouncing ball, text, shapes, a tone, a save file; it uses the
keyboard, the mouse, the date, `random()` and files). Nothing else is needed.

| Test | What it compares or checks |
|---|---|
| native == sandbox | clock, picture and sound hashes every 30 steps of 300, on a route with keys and the mouse |
| a long route | a route of 1,100 input changes (a mouse move every step) gives the native reference's digests in the sandbox: `run-wbx` takes as many changes as the command line holds |
| native twice | the same route lands the same |
| the host stalling | 700 ms stalls of the host change nothing |
| a savestate every step | a state saved and loaded before every step changes nothing |
| a fresh host | the state moved to a new process at step 150 lands the same |
| the keys and the pointer | the picture after the route differs from the untouched game's |
| another random seed | the `randomSeed` setting changes the game |
| the game's date | `startTime` is the date, and it runs with the steps |
| the tone | the sound is the same in both, then silence |
| save data | the files written are exported, and a game started from them carries on |
| a file that is not a game | it is refused, with its reason, in both |
| a function OpenGMK lacks | a game that calls `show_message` stops with "This game called show_message, which OpenGMK does not implement yet.", in both and through chimera-run |
| the pointer on the screen | a game that moves its window and reads the pointer with `display_mouse_get_x/y` draws what the plain game draws on the route, in both and through a savestate before every step |
| looking around with the mouse | a game that turns by how far the pointer is from the middle of the screen and puts it back with `display_mouse_set` every step turns by exactly the expected amount, and not at all with the pointer at the centre; the same in both and through a savestate before every step |
| a game with a lot of pictures | a game of six 4096 x 4096 sprites (384 MiB) starts and runs in the sandbox, the same as native (it needs a 512 MiB texture) |
| a game that is a zip of its folder | the game slot takes a zip: the game's .exe is found in it (in another folder and case), a sound it loads from the folder beside it is found: same in both and through savestates, and the picture shows it |
| a zip with other .exe files | two .exe files that are not games beside the game: the game runs, the same |
| a zip with no game | refused with a sentence naming the .exe files it holds, and one with no .exe says so, in both |
| a sound DLL's stand-in | a game that calls `gmfmodsimple.dll` runs, the same in both and through a savestate before every step, and its answer shows in the picture |
| a DLL that cannot run | a game that calls `mystery.dll` stops (at its tenth step) or does not start (in its first event), with a sentence naming the DLL and the function, in both and through chimera-run, and no panic text |
| an extension's library, never called | a game that carries a GameMaker extension with `mystery.dll` and never calls it starts and runs: the same digests as the game without it, in both |
| an extension's library, called | the same game calling the function at its tenth step stops with the sentence naming `mystery.dll` and the function, in both and through chimera-run, and no panic text |
| an extension's sound DLL | an extension holding `gmfmodsimple.dll`, called, runs on the stand-in, the same in both and through a savestate before every step, and its answer shows in the picture |
| GameMaker 8's highscore list | a game that fills, adds to and reads the highscore list keeps GameMaker 8's order (two equal scores, one too low to go in); the list is the save file `GameMaker highscores.txt`, the same in both, and a second session started from it carries it on; the pictures agree in both and through a savestate before every step |
| fog | a game that draws white shapes and text under fog of `c_aqua` that covers them draws exactly what it draws in `c_aqua` with no fog, every tenth step, in both and through a savestate before every step |
| Microsoft ADPCM sounds | a game whose tone is a Microsoft ADPCM WAV file, mono and then stereo (blocks of 45 and 51 bytes, a last block cut short), sounds exactly as the same game with the 16-bit samples the encoder made, in both and through a savestate before every step |
| a game's included files | a game carrying three included files (for its folder, for the temporary folder, for nowhere) reads the first two at its tenth step and draws what a game that adds the same numbers draws, in both and through a savestate before every step; they are not save data |
| the engine | the package, through chimera-run, plays the route; its picture is `run-wbx`'s |

Then the frontend test, which needs the package in the Chimera checkout, the
native reference and the test game (the test script built them):
`waterbox/tests/run-frontend.sh --chimera-root <chimera>` plays the same route
in a project through chimera-run and through Chimera's window run `--headless`
(no display), each last picture the native reference's, and checks that the
package's key bindings become Chimera's defaults.

Then Chimera's contract tests on the package:
`<chimera>/build/meson-linux/source/ui/test-packages <folder holding the package>`.

## Trying a real game

The test game is the only one the test script runs. One real game, Sonic.exe
Nightmare Beginning (2017), was tried by hand (docs/PLAN.md, issue 646).

```sh
build/wbx/run-wbx build/wbx/core.wbx /path/to/game.exe --frames 600 --digest-every 100 --screenshot 599=/tmp/last.tga
build/run-native/release/run-native /path/to/game.exe --frames 600 --digest-every 100
```

The two print the same lines when the game plays the same in both.
A game that loads files from beside its `.exe` (a Sound folder) is given as a
`.zip` of its folder, to both runners as to Chimera's game slot. In Chimera,
create a project with the `.exe` in the Game slot.

## Troubleshooting

- `the series does not apply` or `partly patched`: `extern/OpenGMK` was moved or
  edited; see AGENTS.md.
- `miniBox C++ guest kit missing`: build `meson-cpp` in miniBox first.
- A step that fails in a fraction of a second with no output failed on stdout:
  read `build/gate/build-*.log`.
