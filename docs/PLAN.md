# Chimera core: OpenGMK (GameMaker 8 games)

Requested in Chimera issue 604 (a runner for GameMaker 8 games and one for
GameMaker Studio games). OpenGMK is the first; the second, OpenGM, is C# and
needs a .NET runtime the sandbox does not have, so it is not part of this.
Decided by the owner on 2026-11-17: OpenGMK becomes a game core, built only
(the player brings their own GameMaker 8 `.exe`; CI proves the build and the
package's declarations, and runs on a game made here).

## Is it feasible: the answers (2026-11-20)

- **May it be distributed, modified?** OpenGMK is GPL-2.0-only
  (`LICENCE.md`, SPDX `GPL-2.0-only`). A core is OpenGMK's source with patches,
  published as a binary package with its licence texts and a link to the
  source it was built from, which `package-licenses.json` and
  `package-licenses.py` do for every core. The Rust dependencies are MIT, BSD,
  Zlib, Unlicense or CC0 (each under that option where it offers more); none
  is Apache-2.0 only, which GPL-2.0-only cannot take. `gl_generator`, which is,
  runs when OpenGMK is built and is not in the package. udon (OpenGMK's sound
  library) is GPL-2.0-only too. The package may ship: the core, Mesa (MIT),
  OpenGMK's embedded data (the font GameMaker games draw text with, and the
  particle shapes), the licence texts. It ships no game.
  One point is open: OpenGMK's repository does not restate the licence of
  `data/arimo.dat` (a GameMaker 8 export of the Arimo font); Arimo is
  published under Apache-2.0 by Google Fonts. It is data, not linked code, and
  named in `package-licenses.json`; the owner may want to confirm it.
- **Can it be one thread on one clock?** Yes, with four changes. (1) Its
  window and its clock: OpenGMK runs a frame loop on the host's time and
  sleeps between frames; the core calls one step (`chimera_step`, patch 6),
  the game's date is a setting plus the steps run (OpenGMK already had a
  spoofed clock for replays), and the sleep is removed. (2) Randomness:
  `randomize()` drew from the host; it draws from the core's own sequence
  (a setting). (3) Threads: sound mixing and game-data reading used threads;
  the mixer is pulled a step at a time (OpenGMK already had that mode, for
  recording videos) and the data is read on one thread. (4) The host's time
  zone: the date is UTC.
- **Where does the picture come from?** An OpenGL renderer drawn by Mesa's
  llvmpipe (softpipe until 2026-11-28: see "Drawing with llvmpipe") compiled
  into the core (the second way in porting-a-core.md).
  OpenGMK needs OpenGL 3.3; the software driver behind OSMesa gives a 3.3 compatibility
  context, which its shaders accept. The picture is read from OSMesa's buffer,
  so it is the same on every host. The GPU bridge is not used (and would put a
  game's textures outside the savestate).
- **Does it recompile?** No. GML is compiled by OpenGMK to its own
  instructions and interpreted.
- **What must the user bring?** The game: a GameMaker 8.0 or 8.1 `.exe`. A
  game that calls a Windows DLL (`external_call`, or a function of a DLL inside
  a GameMaker extension) cannot, except for the sound DLLs OpenGMK answers
  itself and the core runs silently (there is no Windows in the sandbox); any
  other DLL stops the game, when it calls it, with a sentence naming it. See
  "A Windows library the game calls (2026-11-25)".
- **What can a test run on a public runner?** The game made here
  (`waterbox/tests/mkgame`). OpenGMK reads a game's `.exe` through its own
  reader (gm8exe), which also has the writers for every asset, so the maker is
  small: it writes the Windows executable's frame, the two scramblings of the
  data and the assets (one object with GML in three events, one room, one
  generated tone). It is all this repository's own work, so it may be kept.
- **How big is it?** `memoryLayoutMiB` 512/16/16/256/3072 (the last was 1024 until issue 646): a
  game's pictures and sounds are unpacked on the heap and its textures are
  made in the last area; the test game uses little of it.

No change to Chimera or miniBox was needed.

## What the core is

Rust, like the Ruffle and touchHLE cores; the recipe is theirs: a nightly
compiler, `-Z build-std` for a copy of the musl target with the large code
model, no red zone and no native thread-local variables
(`guest/waterbox-guest.json`), linked with miniBox's C++ kit and a guest Mesa.
`guest/src/lib.rs` has the exports; `run-native` is the same crate on the host
so the two can be compared.

| Part | Decision |
|---|---|
| Window | a stand-in crate, `ramen`, with the types OpenGMK touches and nothing behind them (patch 1) |
| Sound | OpenGMK's mixer, pulled a step at a time: 44.1 kHz stereo, a step's share of a second of samples with the remainder carried; udon without its devices (patch 2) |
| Picture | OSMesa; the window's framebuffer is bound for the one call that makes Mesa copy the picture out (patch 3) |
| Clock, randomness | patch 4 |
| One thread | patch 5 |
| Steps | `chimera_start` and `chimera_step` (patch 6), which is the body of OpenGMK's frame loop with the window, the limiter and the host's clock taken out |
| Files | the files a game writes are in memory (`memfs.rs`); a file it did not write is read from the files the project mounted. Export Save Data lists them, a `savedata` slot puts them back |
| Game State | the game's own numbers are a memory domain with a property table; a value changed there reaches the game before the next step |

A room transition (a fade, a slide) is drawn by OpenGMK in one call, several
pictures long; it is inside one step of the movie, as upstream's replays have
it. A step is as long as the room's speed makes it (`GetVsyncNumerator`).

### What the core does not do

- `external_call`/`external_define` of a DLL, GameMaker extensions' DLLs, the
  clipboard, `execute_program`, `execute_shell`: nothing to run them on. The
  one exception is the sound DLLs listed in "A Windows library the game calls
  (2026-11-25)", which run silently. A game that calls any other DLL stops,
  and the person is told which DLL.
- `file_find_first` and the directory functions see only the files the game
  has written, and the folder it started in is empty, except for what a game
  given as a zip brings (see "A game given as a zip (2026-11-26)"). A game
  that loads files at run time (a sprite, a sound) from a bare .exe does not
  find them.
- Games for GameMaker Studio and later.
- Video and sound capture, and OpenGMK's tool-assisted-speedrun window: those
  are Chimera's.
- The same real game has not been run (none whose licence allows it was
  found); see "What was proved" below.

## A function OpenGMK does not have (2026-11-20)

OpenGMK does not implement every GameMaker function: 264 of them (`show_message`
for one) are stubs that panic with "Called unimplemented kernel function
<name>". Before, the core stopped with that panic's text, a Rust source file and
a line number. Decided by the owner on 2026-11-20: the person gets a plain
sentence naming the function, "This game called show_message, which OpenGMK does
not implement yet."

- The core installs a panic hook when it starts (`say_unimplemented_functions`
  in `guest/src/lib.rs`). For that one panic it writes the sentence, taken from
  `languages/en.json` (`error.unimplemented`), as the machine's last words and
  nothing else; any other panic keeps its own text. The machine then stops as
  any panic stops it.
- Chimera shows what a stopped machine said: "the core stopped: the core
  aborted. It said: This game called show_message, which OpenGMK does not
  implement yet." The game's stopped step is not played, and the person can go
  back to an earlier state as after any stop.
- The text exists in all 26 tables Chimera has (`error.unimplemented`, in
  `waterbox/i18n/texts.py`; `write-languages.py` writes the files). What the
  window shows for a stopped machine is the machine's own words, which Chimera
  does not look up in the tables (it does for a game that fails to start), so
  today the sentence shows in English in every language. A later change in
  Chimera that puts a stop's reason through the tables would show the
  translations; the core would then write the key and its argument instead.
  Chimera was not changed for this.
- The test script has a test for it: `mkgame <exe> show_message` makes a game
  that calls `show_message` at its tenth step; the native reference, the
  sandbox and chimera-run (the package in a project) each must print the
  sentence. Broken on purpose, the test runs the game that calls nothing and
  fails.
- Not covered: the six other places OpenGMK stops with `todo!` (reading or
  setting `keyboard_lastchar` and `keyboard_string`, and the functions
  `keyboard_key_press` and `keyboard_key_release`), which keep the panic's text.
- Only the test game made by this repository's own tests was run. No real
  GameMaker 8 game was run: which functions real games call that OpenGMK lacks
  is not known. The owner chose to publish the core as tested on 2026-11-20.

## A Windows library the game calls (2026-11-25)

Some games call a Windows DLL with `external_define` and `external_call`.
Upstream OpenGMK runs it in a helper program (`gm8emulator-wow64.exe`, through
wine on Linux) that it starts as a second process. The sandbox has no Windows,
no second process and no path of its own program, so upstream's code panicked
with "no /proc/self/exe available" (issue 641, a fan game that calls a DLL).
Decided by the owner on 2026-11-25:

- A game that asks for a DLL the core cannot run stops with one sentence naming
  it: "This game calls a Windows library (mystery.dll, function Foo), which
  this core cannot run." Patch 0008 makes `ExternalManager::define` answer with
  an error that carries the library's file name and the function instead of
  starting the helper. The core turns that into the sentence
  (`error.no_library`, in all 26 tables). If the game asks in its first event
  the game does not start and Chimera says so as for any game that cannot
  start; if it asks later the machine stops with the sentence as its last
  words, as for a function OpenGMK lacks.
- OpenGMK's own silent stand-ins for sound DLLs are on. Upstream turns them on
  only when it records (`dummy_audio`); the core passes true, so a game that
  only uses `gmfmodsimple.dll`, `ssound.dll`, `supersound.dll`, `sgaudio.dll`,
  `sxms-3.dll` or `caster.dll` runs, without that sound. (`gmeffect_0.1.dll`
  was already answered silently upstream.) Each call answers a fixed value and
  does nothing else, so a game that checks what the DLL answered gets "all
  zero" (or "1" from `FMODSoundAdd`, "Yes" from `SS_Init`).
- Determinism and savestates: a stand-in reads nothing of the host and keeps no
  state. A savestate holds only the list of declared externals (library,
  function, types), and loading it makes the stand-ins again, so it round-trips;
  the sound a game would have made through the DLL is not made, and the
  core's sound is already outside the savestate. The test script checks a game
  that uses a stand-in under a savestate before every step.
- A DLL inside a GameMaker extension (not `external_define`): the same two
  rules. A DLL with a stand-in runs on it (upstream's list goes by the DLL's
  file name, which is the extension file's name). Any other is passed over at
  start with a warning on the log, as upstream does for a library that fails to
  load, and the game starts and runs; but upstream then answers 0 to every call
  of its functions, so a game could go on, different from the real thing,
  without saying so. Chosen by the owner on 2026-11-25: a call to a function of
  such a DLL stops the game with the same sentence (the DLL's file name and the
  function's name in the DLL, not the name GML calls it by). Patch 0009 keeps a
  marker for that function in place of "nothing" (`ExtensionFunction::NoLibrary`,
  holding patch 0008's text) and calling it is an error carrying the text, which
  the core turns into the sentence through the same path as for
  `external_define`. A game that never calls the DLL is unchanged. The
  extension's initializer and finalizer functions are called by the engine, not
  by the game, so for such a DLL they are passed over (they answer nothing), or
  every game with that extension would stop at its start. GML functions of an
  extension are not affected. Which DLL a real game needs, and whether any real
  game works now, was not tried: no game was run, only the test game.
- Tests: `mkgame <exe> dll:gmfmodsimple.dll:FMODSoundAdd` calls a stand-in at
  its tenth step (`standin`: native, sandbox and a savestate before every step
  agree, and the answer shows in the picture); `dll:mystery.dll:Foo` and
  `dllc:mystery.dll:Foo` ask for an unknown DLL at the tenth step and in the
  first event (`nolibrary`: the sentence, in the native reference, the sandbox
  and chimera-run, and no mention of the helper program or a panic).
  `mkgame <exe> ext:LIBRARY:FUNCTION` makes a game with a GameMaker extension
  holding that library and function (GML name `ext_FUNCTION`) and never calling
  it, `extcall:...` calls it at the tenth step too. Three tests: `extunused`
  (`ext:mystery.dll:Foo`: the game starts and runs, with the same digests as
  the game without the extension, in the native reference and the sandbox, and
  the log says the function was passed over), `extcalled`
  (`extcall:mystery.dll:Foo`: the sentence, in the native reference, the sandbox
  and chimera-run, and no panic text) and `extstandin`
  (`extcall:gmfmodsimple.dll:FMODSoundAdd`: it runs silently on the stand-in,
  the same in both and through a savestate before every step, and the answer
  shows in the picture).

## A game with a lot of pictures (2026-11-26, issue 646)

Sonic.exe Nightmare Beginning (the 2017 version, a free fan game, English
build from its author's Game Jolt page) did not start: "Failed to allocate
texture on GPU! (OpenGL code 1285)", which is GL_OUT_OF_MEMORY. It is not the
player's graphics card: the core draws with Mesa's softpipe inside the
sandbox on every machine, so the same failure happens on Linux and Windows.

What was seen (Linux, through `run-wbx`, the sandbox's own memory):

- OpenGMK asks the OpenGL for its largest texture size (softpipe says 16384)
  and packs all the game's sprites and backgrounds into textures that grow
  by doubling up to that size. This game's pictures need one texture of
  16384 x 8192 pixels, which is 512 MiB.
- The pictures are first unpacked on the heap and then copied into that
  texture, and both live at once. The memory the game maps itself (the last
  number of `memoryLayoutMiB`) was 1024 MiB. miniBox printed "arena
  exhausted: 512 MiB wanted, 442..500 MiB free", and Mesa answered
  GL_OUT_OF_MEMORY. (With the texture limited to 8192 x 8192 it needed two
  such textures and failed on the second one, 244 MiB free of 256 wanted.)
- With the area at 1536 MiB the game starts; 3072 MiB was chosen so that the
  largest texture Mesa allows (16384 x 16384, 1 GiB) also fits with the
  pictures. Only the pages a game touches cost anything, and other cores
  declare as much.

Test: `run-gate.sh` makes a game of six sprites of 4096 x 4096 pixels
(`mkgame OUT.exe bigpics`), runs it natively and in the sandbox and compares
the pictures. Before the change it stopped with the error above (checked by
giving the sandbox 1024 MiB again, which is what `-b` did until 2026-12-01);
after it, both agree. On 2026-12-01 the test game ran with 1024 MiB, so `-b`
no longer broke this test; it failed to make its texture with 768 MiB and with
512 MiB. Why 1024 MiB is now enough was not looked into. `-b` now gives 512 MiB:
the texture alone is 512 MiB and the area holds other things too, so it cannot
be made however little else is there. Not tried: the Windows build of the
package, and a real card (the core never uses one).

## Speed on a real game (2026-11-27, issue 665)

Sonic.exe Nightmare Beginning (2017) plays at about 2.5 steps a second in its
data-select screen on a machine under heavy load, native and sandbox alike
(the game asks for 60). Measured: about 90 percent of the time is softpipe
running the game's pixel shader in its interpreter (about 475,000 pixels and
3 million shader instructions a step); sampling the textures, the 16384 x 8192
texture, the copy of the picture and the sandbox itself are each under 5
percent. The sandbox does not slow the picture down: the native reference is
as slow.

Mesa is now built with `-Dbuildtype=release` (optimization level 3, no
assertions) for both flavours: 1.2 to 1.4 times as many steps a second, the
same picture (digests at steps 500, 600 and 700, native and sandbox, equal to
the build before). Nothing that would change the picture was changed; the
options measured are in issue 665.

## Drawing with llvmpipe (user-decided, 2026-11-28, issue 665)

The owner chose to draw with Mesa's llvmpipe, which turns each shader into
machine code with LLVM, instead of softpipe, which interprets it. Chimera's
Godot, Ikemen GO and Supermodel cores draw this way already; this core uses
their recipe (Mesa 24.0.9, LLVM 18.1.8, `waterbox/build-llvm.sh`,
`waterbox/mesa-patches/0001`, `waterbox/jit-symbols.c`).

Measured on Sonic.exe Nightmare Beginning, the same 700 steps of input, one
pinned core of a machine with a load of about 1 (steps a second):

| steps | softpipe native | softpipe sandbox | llvmpipe native | llvmpipe sandbox |
|---|---|---|---|---|
| 200 to 400 | 85 to 126 | 85 to 124 | 556 to 483 | 550 to 365 |
| 500 to 600 | 17.1 | 16.9 | 138 | 136 |
| 600 to 700 | 8.8 | 8.7 | 73.1 | 73.0 |

The game asks for 60. (The 2.5 to 3.5 steps a second of the issue were
measured on a machine under a load of 340; the proportion, 8.4 times, is the
same.) Starting the game takes about 11 s in the sandbox and 4.5 s natively,
as before.

What was decided and checked:

- **One picture on every computer.** Mesa is told of one baseline x86-64 CPU
  (SSE2, 128-bit vectors, one processor) and LLVM generates code for
  "x86-64" whatever the computer is. No AVX2 setting (the owner, 2026-11-28).
  Built without that, the same Mesa on this machine drew another picture at 53
  of 71 checkpoints; with it, every run is the same. `LP_NUM_THREADS` and
  `LP_NATIVE_VECTOR_WIDTH` change nothing in the pinned build. Only one CPU
  model (an AMD) was tried; the sandbox does not use the host's maths library
  and agrees with the native reference to the pixel.
- **Savestates and determinism.** Checkpoints every 10 steps over 700 steps
  (and every 50 over 1500) are the same native and sandbox, run to run, with a
  save and load before every step, and with the host torn down and rebuilt
  half way. The compiled shader code is in the machine's memory, so it is
  saved and restored. A state is 23 MB instead of 18 MB (1.5 MB instead of
  0.45 MB compressed).
- **Machine spec 3.** The core declares `__wbx_machine_spec = 3`
  (`waterbox/guest-syscalls.cpp`). LLVM's code generator maps memory with a
  bare address hint; under spec 2 miniBox takes that as a fixed address even
  over memory in use (the same cause as Supermodel's first-frame crash);
  under spec 3 it puts it elsewhere. Pictures and speed are the same under
  both here; the declaration is a safety.
- **Mesa's shader cache is off** (`-Dshader-cache=disabled`). llvmpipe's
  cache wrote compiled shaders to `~/.cache/mesa_shader_cache` from the native
  reference, a file written on the host.
- **The pictures change once.** llvmpipe's picture is close to softpipe's (on
  screenshots at steps 100 to 700, 53 to 2130 of 1,228,800 bytes differ) but
  not equal, so a movie recorded with the softpipe core must be played again
  from the start to see the same pictures; the game's own state and its steps
  do not change. No test stores a softpipe picture: the test script's checks
  compare two runs.
- **Size.** Package 10.5 MB with softpipe, 35.1 MB with LLVM built for speed,
  26.5 MB with the sandbox's LLVM built for size (`-Os`; core.wbx without debug
  sections 46 MB, 114 MB, 95 MB). LLVM's own optimisation level does not
  change the code it generates: the pictures are equal and the speed is equal
  (73.0 steps a second). Two libraries, LLVM's disassemblers (Mesa uses them
  only for debug dumps), are built at `-O2`, because GNU ld 2.42 refuses their
  `-Os` objects. `-ffunction-sections` with `--gc-sections` was tried and
  gave the same ld error; it is not used.
- **Build.** `build-llvm.sh native` and `guest` run before `setup-mesa.sh`
  (`build-package.sh` and `run-gate.sh` do it); each LLVM takes a few minutes
  on a machine with 64 jobs and about fifteen on a small one. CI caches
  `build/llvm-native`, `build/llvm-guest`, `build/mesa` and `build/deps`,
  keyed by the scripts and the Mesa patch. The package is one x86-64 guest
  for Windows, Linux and macOS: only Linux builds it (CI has one job), so
  there is nothing LLVM or Mesa to build for the other two.
- **Licence.** LLVM (Apache-2.0 with the LLVM exception) is in
  `package-licenses.json` and its licence text in `waterbox/licenses/`.
- **Not proved.** Windows and macOS (the same package; macOS cannot map memory
  writable and executable at once, and the sandbox gives a page RW or RX
  there, which is how LLVM's loader uses it; not run), a second CPU model,
  aarch64 (the core ships for x86-64 only; llvmpipe's CPU pin is an x86
  patch), and any game other than Sonic.exe Nightmare Beginning.

## A game given as a zip (2026-11-26, issue 646; the way chosen by the owner, 2026-11-26)

After the memory fix above, Sonic.exe Nightmare Beginning started but stopped
at step 63 with "nonexistent asset id -1 (sound)". The cause was found by
reading the game's code (a small program built on OpenGMK's own `gm8exe`
reader listed every object, script and room code):

- The game has no sounds inside its .exe (all 140 sound slots are empty). Its
  first object, `Sounder`, builds the names `working_directory +
  "/Sound/<name>.mp3"` (or .wav) and calls `sound_add` on each.
- The core mounted only the .exe, so every `sound_add` found no file and
  answered -1, as GameMaker does for a missing file. The game then played
  sound -1, and OpenGMK's `sound_play` stops on an unknown sound (its source,
  `kernel.rs`). So the -1 was a missing-file answer, not a failure of the
  core's sound; no stand-in DLL or extension was involved. Whether the
  original runner tolerates `sound_play(-1)` was not looked up and was not
  needed; the core does not change that.

What was decided (owner, 2026-11-26): the game slot takes the .exe as before,
or a .zip of the game's whole folder, as the ScummVM core's slot does. No
other slot.

- With a zip the core finds the game's .exe inside: the only .exe at any
  depth, or, if there are several, the one OpenGMK can read as a GameMaker 8
  game (it tries to read each; the others are setup programs and the like).
  If none is a game, or more than one is, the game does not start and the
  sentence names the .exe files it found ("None of the .exe files in the
  game's zip is a GameMaker 8 game: A, B"). A zip with no .exe says so. The
  texts are in every language the core has (translated by the agent that wrote
  them, not reviewed by a native speaker).
- The game's working directory is the .exe's folder inside the zip: its other
  files, and what is below them, are read into read-only memory at start
  (patch 0010, `memfs::put_asset`), before the machine is sealed, so
  savestates and replays see them and they are never listed as save data. A
  name is matched without regard to upper or lower case, as Windows does, and
  without the game's `working_directory` in front (that is `/` in the sandbox
  and a temporary folder in the native reference). Every read of a game's file
  goes through `memfs` (`sound_add`, `file_exists`, `file_bin_open`...), so
  they all find these files. Files outside the .exe's folder cannot be named by
  the game and are dropped.
- A plain .exe is untouched. The project pins the zip's hash as it pins the
  .exe's.

What was seen (Linux, sandbox, `run-wbx`, the real game from a zip of its
downloaded folder): see "What was proved" in the commit; the game runs past
step 63 where it stopped.

Tests (`run-gate.sh`): `ownfiles` (a zip with `Folder/Game.EXE` and
`Folder/Sound/tone.WAV`, the game asks for `/sound/Tone.wav`: native, sandbox
and a savestate before every step agree, and the picture shows the sound was
loaded, unlike the bare .exe), `zipchoice` (two .exe files that are not games
beside the game: it runs the same), `zipnogame` (no game in the zip: refused
with the .exe files named; no .exe: says so). Each was broken on purpose once.

## The pointer on the screen (chimera#700)

The free game imscared (the download named imscared.exe, SHA-1
5cc5d3657904bf17ce0128afd58d8e0c16078247) stopped when its first 3D room
started: "This game called display_mouse_get_x, which OpenGMK does not
implement yet." Upstream has the same gap: at the commit this core builds
(9e4282e, the newest on its main branch on 2026-11-30) `display_mouse_get_x`,
`display_mouse_get_y` and `display_mouse_set` all stop with "Called
unimplemented kernel function". That was read in its source; upstream's own
program was not run. Patch 11 adds the three.

### display_mouse_get_x and display_mouse_get_y (user-decided, 2026-11-30, chimera#700)

Check that upstream lacks it too, then add `display_mouse_get_x` and its `_y`
sibling, reading the mouse as the window's mouse functions do, and test with
imscared to gameplay. So they are the window's place (`window_get_x/y`: 0,0
until the game moves its window) plus the pointer in the window
(`window_mouse_get_x/y`), which is the step's input.

### display_mouse_set, and what the input means after it (user-decided, 2026-12-01, chimera#700)

Both adding this function and the rule below were first chosen by the agent
that made the change. The owner was then shown the rule, the turned view it
gives in the first 3D step (below) and the other choices, and decided to keep
the rule. The other choices were placing game windows in the middle of the
screen as well, using how far the input moved since the last step, and
leaving the function out.

Imscared calls `display_mouse_set` in the same event, so with only the two
functions above it stops there. The function moves the game's pointer, never
the host's; `mouse_x`, `window_mouse_get_x` and the rest see the new place at
once.

In its Draw event imscared turns by
`(display_mouse_get_x() - display_get_width() / 2) / 15` degrees (and the same
for up and down), then puts the pointer back in the middle of the screen. A
real mouse that does not move then turns nothing. The movie's pointer is a
place in the window, not a movement, so if the next step simply used that place
the view would turn by itself on every step (the window is at 0,0 and the
middle of the 1280 x 720 screen is at 640,360).

So in the one step after the game put the pointer somewhere, the input's
distance from the centre of the window is how far the pointer moved from there.
At the centre (4096, where the axes rest) it did not move; to keep turning, hold
it away from the centre. In every other step the input is the place, as before.

- From the code (no old movie was replayed): a game that never calls
  `display_mouse_set` gets the same pointer as before, and a game that called
  any of the three stopped there.
- A game that puts the pointer somewhere only once sees the rule for one step,
  then the pointer is where the input says again (on a real computer it would
  stay).
- **The first 3D step turns the view.** The game has not put the pointer
  anywhere yet, so it reads the pointer's place in its 180 x 180 window, which
  can never be the middle of the screen. Measured in imscared (its first 3D
  step is step 540 of the movie below): the game starts at direction 0 and
  looking level, and that step leaves the view at

  | Pointer in that step | Read | Direction | Up |
  |---|---|---|---|
  | the centre (4096,4096), where the axes rest | 90,90 | 36.67 degrees | 18 degrees |
  | the top left (0,0) | 0,0 | 42.67 | 24 |
  | the bottom right (8191,8191) | 179,179 | 30.73 | 12.07 |

  No place of the pointer avoids it, but a movie can turn the view back: from
  the centre's start, 18 steps of 30 pixels right and 15 down and one of 10
  right gave direction 0 and level, and the same picture, every pixel, as when
  the first reads were answered 640,360 (the game's own start).

### Tests

`run-gate.sh`: `screenmouse` (a game that moves its window and reads the
pointer on the screen draws what the plain game draws) and `mouselook` (a game
that turns and puts the pointer back every step: 20 pixels off the centre for
ten steps turns exactly the expected amount, and the centre turns nothing, each
compared with the picture of a game whose numbers are fixed). Both compare
native, sandbox and a savestate before every step. Broken on purpose (the
window is not moved; the pointer is not put back), both fail.

Imscared, tried by hand on Linux on 2026-12-01. Without patch 11 the native
reference stops between steps 500 and 1000 with the issue's sentence. With it, a
movie of 1000 steps: Enter through the text, then in the first 3D room, before
any walking (the angles are from a copy of the native reference that also logs
what the game reads and the view it sets; its hashes are the same):

- Steps 700 to 709, 30 pixels right of the centre: the direction goes from 36.67
  to 16.67 degrees, 2 a step, and the walls move left in the picture. It stays
  there with the pointer at the centre. Steps 750 to 759, 30 pixels left, bring
  it back to 36.67, and it stays there.
- Steps 800 to 809, 15 pixels up, and 850 to 859, 15 down: the same for up and
  down, 1 degree a step, from 18 to 28 degrees and back. The game limits this
  angle to 80 degrees either way; these turns do not reach the limit.
- Each time the picture after turning back is the picture before turning, every
  pixel. The angles are sums of fractions, so between the two they can differ
  in the last digit shown (28.000000000001 degrees at step 809), which does
  not show in a picture.
- Steps 900 to 914, W held: the player walks 19.5 units in all, slows down as
  the game's friction has it and stops by step 921, before the wall.

Native and sandbox have the same clock, picture and sound hashes at every tenth
step; so has the sandbox with a savestate saved and loaded before every one of
the 1000 steps; the last picture through chimera-run in a project is the
sandbox's, every pixel the same. An earlier movie of 2000 steps (walking, then
turning beside a wall) had the same hashes, every 100 steps, in native, the
sandbox and with the state moved to a new process half way. Only the first 3D
room was played, not the whole game.

Still missing, from a search of the game's scripts: imscared also names
`sound_3d_set_sound_distance` and `sound_3d_set_sound_position` (in the objects
objwf, objwfhome and obj_sing), `get_string`, `message_text_font`,
`message_background`, `message_button`, `message_input_color` and
`show_message` (in the room passRoom), and an `action_splash_web` action. All
are unimplemented upstream too, so the game is expected to stop where it calls
one; none was reached, and none is a pointer function, so none was added.

## GameMaker 8's highscore list (chimera#714)

Spelunky 1.1 (the free original from spelunkyworld.com/original.html,
`Spelunky.exe` SHA-1 12cb9517e70758fc7ccd3050e45952241221f7b2) did not start:
"This game called highscore_value, which OpenGMK does not implement yet."
Upstream has the same gap: at the commit this core builds (9e4282e) all fourteen
highscore functions stop with "Called unimplemented kernel function". That was
read in its source. Upstream's own program could not be run on the test
machine: under Xvfb it stops at once with "upgrade your drivers Thanks", because
it insists on the GLX extension GLX_EXT_swap_control, which Xvfb with Mesa does
not offer.

### What was added (2026-12-02, chimera#714)

The owner's decision (user-decided, 2026-12-02): "Check upstream, then add it":
confirm upstream lacks it, add it and the related highscore functions the game
needs, and test Spelunky until play starts. The owner's standing rule
(2026-11-14) also applies: a core changes no file outside the sandbox. That the
functions are deterministic and that the list is kept in the core's save data
was chosen by the contributor, not the owner.

Spelunky keeps its records in the list, not a table of players: each place holds
one record plus an offset (the most money plus 9,000,000 at place 1, the best
time plus 8,000,000 at place 2, and so on down to the minigames at place 10), so
the order the list keeps is the layout of its records. It calls
`highscore_clear`, `highscore_add` and `highscore_value`, and no other
highscore function. Patch 0012 adds those three:

- The list has ten places, the best first, each a name and a score (a whole
  number). An empty place has no name and a score of 0.
- `highscore_add(name, score)` puts the entry above the first place whose score
  is lower, and the last place drops off. A score no higher than the tenth is
  not added, and a score equal to one already there goes below it. That is how
  GameMaker's documentation describes the list; equal scores were not compared
  with the real GameMaker 8.
- `highscore_value(place)` is the score at place 1 to 10, and 0 at any other
  place. `highscore_clear()` empties every place.
- Saving: GameMaker 8 keeps the list in the Windows registry between runs of a
  game. The core keeps it as a file of the game's save data,
  `GameMaker highscores.txt` (a line a place: the score, a tab, the name), in
  the machine's memory, written whenever the list changes and read when the
  game starts. Export Save Data lists it and a project's save-data slot brings
  it back. Nothing outside the sandbox is read or written; a savestate carries
  the list (it is in the machine's memory, and in upstream's own savestate
  too).
- Not added: `highscore_name`, and the functions that show GameMaker's own
  highscore window or draw the list (`highscore_show`, `highscore_show_ext`,
  `highscore_add_current`, the `highscore_set_*` functions, `draw_highscore`,
  `action_highscore_show`). Spelunky calls none of them; a game that does still
  stops with the sentence naming the function.

Test: `highscore` (BUILDING.md). On the core before patch 0012 it fails (the game
stops at `highscore_value`); broken on purpose (one entry left out) it fails.

Spelunky 1.1 with patch 0012, tried on Linux, as the bare `Spelunky.exe` (as in
the issue):

- It starts: its opening text, the night scene, then its title room by step
  1500. Walking left into the START door (Left held from step 1500 to 1568, Up
  from 1580 to 1590) starts play at about step 1600. On a first run the game
  sends the player to its tutorial level, because the list it reads is empty
  (its `scrResetHighscores`). Walking into the SCORES door instead shows its
  records read back from the list: all 0 after that reset, as on a first run.
- The native reference and the sandbox give the same clock, picture and sound
  hashes every 50 steps over 2,300 steps, and so do a savestate saved and
  loaded before every one of 1,700 steps and the state moved to a new process
  at step 850. The save data it exports is the list, Spelunky's records in
  their places (`9000000 MONEY` at place 1 down to `1200001 TUNNEL2` at place
  9; its minigames' 0 does not go in, so place 10 stays empty).
- Its sound and music go through `supersound.dll`, which the core answers with
  its silent stand-in (see "A Windows library the game calls"), so it plays
  without sound.
- Its zip as downloaded (`spelunky_1_1.zip`) is refused: "More than one .exe
  file in the game's zip is a GameMaker 8 game: Spelunky.exe, config.exe".
  `config.exe`, its settings program, is a GameMaker 8 game too. A zip of the
  folder without `config.exe` runs (the same pictures as the bare .exe up to
  step 1,500), and the game then reads its own `keys.cfg`, `settings.cfg` and
  `gamepad.cfg`.
- Not reached on that path: the functions it also names that OpenGMK lacks,
  `show_message`, `show_menu`, `show_info` and `get_integer`. Not tried: a whole
  game, a run that sets a record, Windows.

## Fog drawn red (2026-12-02, chimera#713)

imscared showed its rooms under a red haze that the real game does not have
(issue 713). The game calls `d3d_set_fog(true, c_black, 0, 100)` in most rooms
(and `c_white` in one): fog that darkens what is far away. The core drew it red.

The cause is upstream's renderer, not llvmpipe. The renderer passes its state to
the shaders in one block of memory (`RenderState` in `render/opengl.rs`), which
the shaders read with the GLSL `std140` layout. In `std140` a `vec4` starts on a
multiple of 16 bytes, so the shader reads `fog_colour` at byte 576; Rust put it
at byte 564, right after `fog_end`, and uploaded 580 bytes. The shader read the
fog's colour as (the colour's alpha, which is 1, then two numbers past the end
of the data, 0): pure red, in every game that turns fog on, on any OpenGL.

The owner's decision (user-decided, 2026-12-02), for the fog and for the
Microsoft ADPCM sounds: "Fix both in the core." Checking the whole block, not
only the fog, was the contributor's choice.

- The whole block was checked: the shaders compiled with Mesa (the container's
  Mesa 25.2.8 through EGL; `std140` offsets are fixed by the OpenGL
  specification) report every member's offset, and Rust's `repr(C)` offsets
  were printed beside them. Every member matches (the matrices at 0 and 64, the
  eight lights at 128 with 48 bytes each, the ambient colour at 512, the seven
  flags from 528 to 552, the fog's start and end at 556 and 560) except
  `fog_colour`. The block is 592 bytes.
- Patch 0013 puts 12 bytes of padding before `fog_colour`, so it is at 576 and
  the upload is 592 bytes.
- Old movies play the same game, but every game that turns fog on now draws
  different pictures: a movie recorded with the older core shows other pictures
  from the first fogged step. The game's own state does not change.
- Upstream has the same bug, in the same code; its own program could not be run
  here to show it (see "GameMaker 8's highscore list").

Test: `fog` (BUILDING.md): a game draws white shapes and text under fog of
`c_aqua` that covers all of them, and must draw exactly what the same game draws
in `c_aqua` with no fog, in the native reference, the sandbox and through a
savestate before every step. On the core before patch 0013 it fails (its
picture is not the unfogged one); broken on purpose (fog of `c_lime`) it fails.

imscared, tried on Linux with the issue's own project and movie (5,862 steps):
before patch 0013 its pictures at steps 1999 to 5749 average about 200 red, 45
green and 40 blue (a room behind red fog); with it about 45 to 80 in all three,
walls fading into black. At steps 999, 1999, 2499, 2999, 3999, 4999 and 5749
the native reference's picture is the one Chimera's engine draws from the
project in the sandbox (`chimera-run`), every pixel, before and after.

## Microsoft ADPCM sounds (2026-12-02, chimera#713)

imscared's wardrobe opened without a sound (issue 713). Nine of its sounds
(`sfx_Closet`, `sfx_Keys`, `sfx_Door_shut`, `sfx_wflaugh`, `sfx_stairs`,
`sfx_rundoor`, `sfx_singing`, `sfx_elevatoropen` and `sfx_elevatorgo`) are WAV
files in Microsoft ADPCM (format 2: 4 bits a sample, in blocks of 32 or 64
bytes, stereo). OpenGMK's sound library (udon)
reads only plain PCM and floating-point WAV files, so the game started with
"WARNING: invalid wav data in sound 'sfx_Closet'" and the like, and those sounds
were silent. The core's copy of udon's WAV reader was the same as upstream udon
(rev 1ae3cdc), byte for byte. GameMaker 8 plays such files through Windows' own
ADPCM codec.

The owner's decision (user-decided, 2026-12-02), for these sounds and for the
fog: "Fix both in the core."

- Patch 0014 decodes a Microsoft ADPCM file once, when the game loads it, into
  16-bit samples, and plays those as any 16-bit WAV file. The decoding is
  Microsoft's: each block starts with each channel's predictor (which pair of
  the file's table of coefficients to use), step and last two samples, then a
  nibble a sample, the channels taking turns; all whole-number arithmetic, so
  every computer gets the same samples. Mono and stereo; the table comes from
  the file; a last block cut short is decoded as far as it goes; the number of
  samples is the one the file's `fact` chunk gives.
- Checked against ffmpeg's own decoder (a separate implementation): imscared's
  nine ADPCM files, five files ffmpeg encoded itself (mono and stereo, 11025 to
  44100 Hz, blocks of 256 to 2048 bytes) and the test's two (blocks of 45 and 51
  bytes) decode to the same samples, every one. ffmpeg goes on past the `fact`
  chunk's count to the end of the last block (1 to 1040 more samples a channel,
  the encoder's padding); the core stops at the count.
- Those sounds now play. A game that asks whether one is playing
  (`sound_isplaying`) gets another answer than with the older core, so a movie
  recorded with the older core may go another way from such a step on. A game
  that never plays an ADPCM sound is unchanged.
- Upstream has the same gap. Its own program could not be run here to show it
  (see "GameMaker 8's highscore list").

Test: `adpcm` (BUILDING.md): a game whose tone is a Microsoft ADPCM file, mono
(blocks of 45 bytes) and then stereo (51), with an odd amount of data, a last
block cut short and every coefficient of the table, must sound exactly as the
same game with the 16-bit samples the encoder made (the sound of every step
hashed), in the native reference, the sandbox and through a savestate before
every step. On the core before patch 0014 it fails (silence, "invalid wav
data"); broken on purpose (one sample of the reference one higher) it fails.

imscared, tried on Linux with the issue's own project and movie (5,862 steps):
it no longer says "invalid wav data", in the native reference or through
Chimera's engine (`chimera-run`). Its sound changes in six stretches of steps
between 2677 and 5632, each starting on the step after the game plays one of
those sounds. A copy of the native reference that logs every `sound_play` (not
part of the core) shows which: `sfx_Door_shut` in four of them, `sfx_Keys` (the
key under the nightstand) at step 4816, where the older core played nothing at
all, and `sfx_Closet` (the wardrobe, `obj_closetbig_facedx`, opened with E) at
step 5185, for 43 steps, the length of the file. The pictures at the seven
steps the fog was checked at are the same as with the fog fix alone, native and
through `chimera-run`.

## Long routes in the sandbox's runner (2026-12-02, chimera#713)

`run-wbx`, the runner the test script plays the sandbox with, kept the input
changes of a route (`--press`, `--release`, `--mouse`, `--poke`) in a fixed array
of 1024 on its stack and the screenshots in one of 256, and did not check either.
Issue 713's movie, given as options, has about 2,100 changes: the runner wrote
past the array, its sandbox run went another way from step 3,300 on, and it
stopped with "stack smashing detected". The core was not at fault (the same
movie through Chimera's engine, `chimera-run`, gives the native reference's
pictures). The arrays now have room for every option the command line holds.

Test: `longroute` (BUILDING.md), a route of 1,100 mouse moves, native against
sandbox. With the old runner it fails (the runner stops); broken on purpose (a
different route in the sandbox) it fails.

## A game's included files (2026-12-02, chimera#712)

Sonic.EXE Nightmare Beginning (Last Update), Game Jolt's build
`nb-2017-last-update.zip` (`Nightmare Beginning (Last Update).exe`, SHA-1
9d7d316e2ed40f9efe4349f56affb580bb5fde95), did not start: "failed to extract
included files: Os { code: 2, kind: NotFound ... }". The 2017 version of issue
646 starts.

A GameMaker game can carry files inside its `.exe` ("included files") that the
runner puts in the game's folder, the temporary folder or a folder the game
names when it starts. This version carries one, `NB_TheUprising.wmv` (50,206,279
bytes, for the game's folder, freed from memory once put there). Upstream writes
each such file to the disk with `std::fs::write` and stops if it cannot. In the
sandbox there is no disk to write to; the native reference tried to write
`/NB_TheUprising.wmv` on the host and was refused.

Upstream's own program gets past that step: run on the game's folder under
Xvfb it wrote the file into that folder (50,206,279 bytes) and only then stopped,
at its window (first "Unsupported", for a library the test machine lacked; with
it installed, "upgrade your drivers Thanks": it needs GLX_EXT_swap_control,
which Xvfb with Mesa does not offer). Whether it then starts was not seen.

The owner's decision (user-decided, 2026-12-02): "Keep in memory only.", the
choice that adds nothing for `splash_show_video`. That the native reference
must not write an included file on the host either was the contributor's
choice.

- Patch 0015 puts an included file into the machine's memory instead of on a
  disk: the game finds it by its name, in its folder or the temporary folder
  (or the folder it named), with any of its file functions, as it finds the
  files of a game given as a zip (see "A game given as a zip"). It is read
  only, never part of the save data, and kept in savestates; nothing is
  written to the host, by the sandbox or by the native reference. The game's
  own `export_include_file` and `export_include_file_location` do the same.
  "Remove at the end" has nothing left to do, and "overwrite" is decided
  against what is in memory only.
- Not added: `splash_show_video`. This game plays the file with GameMaker's
  "Show Video" action in its room "Uprising", which it reaches later in the
  game; OpenGMK has not implemented that (upstream neither), so the game
  stops there with "This game called splash_show_video, which OpenGMK does not
  implement yet."

Test: `included` (BUILDING.md). On the core before patch 0015 it fails (the
game does not start); broken on purpose (no file put anywhere) it fails.

Sonic.EXE Nightmare Beginning (Last Update) with patch 0015, tried on Linux as
the zip from Game Jolt: it starts and reaches its language menu ("SELECT YOUR
LANGUAGE") by step 1500. The native reference and the sandbox give the same
hashes every 100 steps over 1,500 steps, and so do a savestate saved and loaded
before every one of 400 steps and the state moved to a new process at step 500
of 1,000; `chimera-run` plays 300 steps of a project made from the zip. The
native reference's temporary folder holds no file afterwards. The game also
carries the GameMaker extension "GM Windows Dialogs", whose library the core
cannot run: its functions are passed over at the start (the log says so), and
the game stops with the sentence naming it if it calls one. Not tried: playing
past the menu, the room with the video, Windows.

## What was proved (2026-11-20)

On the test game (a 320x240 room at 30 steps a second: a ball, text, shapes,
a tone, a save file), on Linux, with a build of Chimera made the same day:

- The test script, `run-gate.sh -r <chimera>`: 14 of 14 pass (table in
  BUILDING.md). Native and sandbox print the same clock, picture and sound
  hashes at every thirtieth of 300 steps on a route of keys and the mouse; a
  savestate saved and loaded before every step, and the state carried to a new
  process half way, change nothing; the host stalling 700 ms twice changes
  nothing; a poke of the score through "Game State" reaches the game in both.
- `run-gate.sh -b`: every one of those tests fails when broken on purpose (13
  of 13; the engine test is not run in that mode). The first version of the
  breaking mode let three tests pass because the baseline was broken too; the
  baseline is now made once, unbroken.
- `waterbox/tests/run-frontend.sh`: the package played through chimera-run and
  through Chimera's window run `--headless` gives the native reference's last
  picture, pixel for pixel (320x240); the package's bindings are Chimera's
  defaults. Broken on purpose: a different reference route fails both picture
  checks; a changed binding fails the bindings check.
- Chimera's contract tests (`test-packages`) on the package: 0 failed.
- The package carries Export Save Data (miniBox's kit window) and the texts in
  all 25 languages.
- Speed, on a machine under a load of about 250: the native reference runs
  the test game at about 80 steps a second after its start, the sandbox at
  about 80; starting a game costs about 7 s in the sandbox (reading the 3.8 MB
  file and compiling the game's GML, with softpipe compiling the shaders). A
  state of the test game is 4.4 MB.

### What was not proved

- **No real game.** OpenGMK's own repository has none, and a freeware
  GameMaker 8 game whose licence plainly allows this use was not found. Every
  claim above is about the test game. What a real game would test that this
  one does not: sprites and backgrounds (textures through softpipe), surfaces,
  3D (`d3d_*`), particles, paths, timelines, views, room transitions, mp3 and
  longer sounds, and a GML function OpenGMK has not implemented (the core
  stops there and says which function; see "A function OpenGMK does not have").
- **Windows and macOS.** The package is the same file; it was run only on
  Linux. (Chimera and miniBox were not changed, so there is nothing for the
  Windows build to compile.)
- **Speed on a real game.** softpipe is a CPU rasteriser: a game that fills a
  large window with many layers each step may run slower than real time.
- **Lag frames.** Every step counts as one that read the controls.
- **A game's own extra files** (see "What the core does not do").

## Turbo states (2026-12-11, Chimera's turbo states check)

Chimera's Turbo seek runs frames without drawing them
(`SetRenderingEnabled(0)`) and stores states on the way; a state stored on
such a frame must be the same bytes as one stored after the same frames
drawn. This core has no `SetRenderingEnabled`: it draws and copies the
picture on every frame, so the two are the same. The owner decided that
every core's test script runs Chimera's check for this (user-decided,
2026-12-10): `run-frontend.sh`'s `engine:turbo-states` plays the test game's
route and compares the states at frames 100, 200 and 300 stored drawn and
not drawn (`chimera-run --check-turbo-states`, about 4 seconds for its 4
runs). The picture changes on the way (frames 50, 150 and 299 are three
different pictures). It passed on the published package of `dc585fd`. It
was not broken on purpose: with no switch, there is nothing in the core to
put back into the state.
