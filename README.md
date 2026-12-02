# Session prompt: Resistance 3 static recompilation for Windows 11 (fresh start)

You are starting a new private project: a **static recompilation of Resistance 3 (PS3, BCES01118,
EU, disc version 01.00) for Windows 11**. The guest's machine code is translated ahead of time into
C++ and compiled into a native Windows program, together with a runtime that provides the PS3's
operating system, system libraries, coprocessors and GPU. This is not an emulator that interprets or
JIT-compiles the game while it runs. There is no earlier code base: you build the recompilers, the
runtime and the renderer from scratch in this repository. **Never publish anything online.**

Working folder: `D:\projects\Resistance 3` (empty apart from `gamedata\`). It holds
`gamedata\RESISTANCE3.ISO` (44 GB, my own disc) and my disc key
`gamedata\Resistance 3 (Europe) (En,Fr,De,Es,It,Nl,Pt,Sv,No,Da,Fi,Pl,Ru).dkey`. Nothing is
extracted yet.

## Hard rules

- Never publish anything online: no pushes, uploads, pastes, issues or forum posts. Pushing to a
  remote happens only when I ask, and only to the private repository I name.
- Nothing from the game disc may be committed or bundled: no executables, code, shaders, textures,
  audio, movies, text or art. Game data lives only in `gamedata/` (git-ignored). Committed files
  hold addresses, sizes, hashes and our own descriptions only.
- No keys in the project. The disc key is my `.dkey` file and is read from `gamedata\` at run
  time. I decrypt the SELF executables myself with RPCS3 (Utilities → Decrypt PS3 Binaries); you
  never handle keys or decrypt executables. Writing the ISO-level disc decryption in our own tool,
  fed with my `.dkey`, is fine.
- Recompiled C++ (`generated*/`) is produced locally from my files and git-ignored. The build and
  the game must require my own game files.
- Patching game code is allowed for performance, stability and game-side bugs: recompiler hooks at
  guest addresses, native replacements of guest functions, skipped logic. Every patch checks the
  code bytes it expects before doing anything, is switchable by an environment variable, and is
  documented in CLAUDE.md (address, what it does, guard, switch).
- Test-run safety on my PC: BelowNormal priority, always a timeout, `--headless` and muted audio
  for unattended runs, never kill game processes you did not start, keep the display awake during
  runs. Ask before any visible run (a window on my screen).
- My own frame captures (F12) in `gamedata\captures` are never deleted. Automated runs capture
  into `gamedata\captures\auto` and move the previous run's files into a subfolder first.
- New features ship opt-in until I have seen them. Keep `docs/OWNER_TESTS.md` as my test queue.
- Never download or run anything from an untrusted source. If a tool is missing, tell me what to
  install and from where; I install it.

## Scope

**Single-player campaign only.** PSN, trophies, clans, HTTP / SSL, sys_net, co-op and competitive
multiplayer get "offline / not available" stubs and no further work. Trophies must still behave
like an installed, empty, working set (an "unavailable" trophy system makes games of this family
re-run their first-run setup every boot). PS Move and PlayStation Eye: "no device". The disc's
bundled demos of other games (`PS3_GAME\PKGDIR`), the stereoscopic `3d_` movies and the
multiplayer levels and movies are never needed.

## Goal and decisions already made

A working, **better-than-PS3** Windows build, not bit-exact emulation. Decided:

- CPU baseline AVX2 + FMA3. x64 only.
- Direct3D 12 renderer; shaders compiled with FXC to Shader Model 5.1 (D3DCompiler, part of
  Windows), so no extra shader compiler is needed.
- 30 fps first, like the PS3. Then 60 fps opt-in with cutscenes held at 30, game time correct at
  both rates. Then 4K (internal resolution scale) at 60.
- Modern input: XInput / SDL-style gamepads, keyboard with a PC layout, direct 1:1 mouse aim.
- **Performance target:** p95 >= 29 fps in gameplay, measured per second: 95 % of one-second
  gameplay windows deliver at least 29 frames. A median of 29.9 fps is not good enough. Gate SPU
  and renderer changes on this; track frames over 34.5 ms as secondary information.

## Machine

- Windows 11 Pro, x64. Check what is installed before the first build and tell me what is missing:
  - Visual Studio 2026 (v18) Community with the C++ workload and **clang-cl**; CMake and Ninja (VS
    ships both). Build with Ninja + clang-cl inside the VS x64 developer environment
    (`vcvars64.bat`); write `build_tools.cmd` / `build_game.cmd` that set the environment up
    themselves.
  - Git (stand-alone or Visual Studio's; it may not be on PATH: find it and record the path).
  - A JDK 21 for single-file Java tools (`java File.java`); there is no Python on this machine.
  - Ghidra (headless analyzer) for decompiling the PPU executable. Language
    `PowerPC:BE:64:A2ALT-32addr`. Headless Ghidra needs `JAVA_HOME` set and stdin from an empty
    file (it waits on "Press any key" after an error otherwise).
  - RPCS3, for me to decrypt the SELF files only. It is never used as a runtime or a reference
    for code.
- PowerShell `Get-Content | Set-Content` garbles UTF-8 text: edit files with the editor tools.
- Keep parallel compiles at a moderate `-j` so test runs are not starved.

## Architecture to build

1. **Disc tool** (`resistance3-discdec`): read the ISO, decrypt it with my `.dkey` (PS3 disc
   encryption: AES-128 per 2048-byte sector in the encrypted regions listed in sector 0), check
   the title (PARAM.SFO), list and extract files, and verify an extraction.
2. **PPU recompiler** (`resistance3-recomp`): load the decrypted ELF (PPU, 64-bit PowerPC with
   VMX, 32-bit addresses, big-endian), find every function (entry, symbols / OPD table, call
   targets, gap scan), resolve jump tables statically, and emit C++ with one host function per
   guest function. Goal: **0 unresolved indirect branches (`bctr`)**. Guest memory is one 4 GB
   reservation with big-endian accessors; registers live in a context structure; calls through
   the TOC / OPD; imports are resolved by NID to HLE functions. A hook list
   (`tools/recomp/hooks_BCES01118.txt`) lets the runtime run native code at chosen guest
   addresses. Emit Ghidra-friendly function lists.
3. **Runtime**: Lv-2 kernel (threads, mutexes, condition variables, event queues and ports,
   semaphores, lwmutex / lwcond, timers, memory, PRX stubs, file system on the extracted disc and
   a user folder), and the cell* libraries as HLE, one file per library, with real structure
   layouts. Save data in a user folder. Fatal errors report the guest function, the guest back
   chain and the host stack.
4. **SPU**: an interpreter (the safety net), MFC DMA, atomics (getllar / putllc / reservation
   lost events), mailboxes, signal-notification registers, events and interrupts, raw SPUs, SPU
   thread groups. **SPURS** as HLE (kernel, workloads, policy modules, tasksets, event flags,
   LF queues, and the job manager the game uses). Then an **SPU recompiler**
   (`resistance3-spurecomp`): SPU code → C++, dispatched by (image, LS address, code hash), with
   a **lockstep mode** that runs both and compares, and a survey mode that records the SPU code
   actually run.
5. **RSX → Direct3D 12**: the FIFO command processor (jumps, calls, returns, the idle word at
   PUT, semaphores, reports, flips), NV40 3D methods, surfaces (colour / depth targets in local
   and main memory, a surface cache), textures (swizzled / tiled layouts, remaps, DXT, float
   formats), NV40 vertex and fragment programs translated to HLSL, a pipeline-state library on
   disk, and a frame capture + standalone replay tool (`resistance3-rsx-replay`) that renders a
   captured frame to PNG. Captures and replays are how the picture gets debugged.
6. **Audio, pad, movies**: cellAudio to WASAPI, cellPad from XInput / keyboard / mouse, the
   game's own Bink decoding runs on its SPUs (nothing to write there beyond SPU support).
7. **Launcher**: `resistance3.exe --elf <EBOOT.elf> --game gamedata\BCES01118`, `--headless`,
   pad scripts and a live command file for automated runs, `--rsx-capture-at <frame>`, and
   environment switches (`RFOM_*` or a prefix you choose; keep one prefix for everything).

Naming: everything user-facing is "Resistance 3" / `resistance3` (window title, executable,
tools `resistance3-*`, captures `resistance3_frame_<n>.rfc`). Per-title files carry the title ID
(`hooks_BCES01118.txt`, `images_BCES01118.txt`, `gamedata/BCES01118/`).

## Tasks, in order

1. **Repository.** `git init` in the working folder; `.gitignore` for `gamedata/`, `build/`,
   `generated*/`. CLAUDE.md with: hard rules, scope, approach, naming, layout, build, a game
   patches table, and "Where things stand" (dated entries). Also `docs/BOOT_BCES01118.md` (the
   boot findings log, dated), `docs/DISCOVERY_BCES01118.md`, `docs/OWNER_TESTS.md`.
2. **Disc tool**, then extract to `gamedata\BCES01118\` in the background (check free space
   first: ~35 GB). Record the inventory in DISCOVERY: sizes, psarc packs, levels, movies, sound
   banks, front-end files, script files.
3. **Stop and ask me** to decrypt `PS3_GAME\USRDIR\EBOOT.BIN` and `game.self` with RPCS3 into
   `EBOOT.elf` / `game.elf`. Meanwhile write the ELF survey tool (Java, single file): segments,
   proc_param SDK version, imports per module with NIDs (a NID → name table built from the
   documented SDK function names), embedded SPU ELFs, string groups.
4. **Discovery** on the ELFs: are EBOOT and game.self the same file; SDK version; imports per
   module and which ones the runtime lacks (mark the out-of-scope network / PSN group);
   embedded SPU ELFs; SPURS middleware (job manager, Edge); FIOS / psarc use; movie codec;
   front-end technology (Lua / Scaleform). Seed a Ghidra project `gamedata\ghidra\rr3` from the
   recompiler's function list with the TOC set.
5. **PPU recompiler** until 0 unresolved `bctr`; then the runtime skeleton and the first
   headless boot (a `tools\boot_headless.ps1` with timeout, priority and log capture). Then the
   import-by-import loop: take the first thing that stops progress, implement it properly with
   real layouts, boot again. Commit per fix; write each finding with its date in CLAUDE.md and
   the boot log.
6. **SPU and SPURS** until the game's job systems run (interpreter first).
7. **RSX**: first picture via capture + replay, then loading screens, first-run setup and notices,
   movies, title screen, main menu, New Game, the first level.
8. **SPU recompile**: survey → image list → `resistance3-spurecomp` → lockstep (0 mismatches is
   the gate) → measure the interpreted share per SPU (keep it under ~1 %).
9. **Renderer correctness** from captures, against PS3 footage I provide. Then frame pacing to the
   p95 target, then 60 fps, mouse aim and keyboard layout, 4K, and the other PC enhancements.
10. Later, when I ask: a settings overlay, shader precompile at first start, an installer that
    rebuilds everything from the user's own disc.

## How to work

- Report after each task what you found and changed and what is next. Ask me only for things
  only I can do (RPCS3 decryption, visible test runs, judging the picture, scope decisions);
  otherwise keep going.
- Headless by default; ask before a visible run.
- Commit per fix with a clear message. Keep CLAUDE.md's "Where things stand" current.
- Measure before and after every performance change, on the same scene, with per-second fps.
- When a guess is cheap to check, check it (a replay, a decompile, a lockstep run) before
  building on it.

## What is already known about this game (from earlier work on this exact disc)

Use these as leads; re-verify each one before relying on it.

**Executable**
- EBOOT.BIN and game.self are byte-identical: one program, one recompile. The boot exitspawns
  into `/app_home/game.self`, which simply relaunches the same executable.
- SDK 3.60, TOC 0x00F09D08, entry 0x00454ADC, 375 imports in 26 modules, about 49,800
  functions. Several "unsupported" instruction words are float constant pools inside `.text`
  that a gap scan turns into fake functions: they are never reached.
- Boot uses the newer cellGame API (`cellGameBootCheck` / `DataCheck` / `ContentPermit` /
  `CreateGameData`). Also needed in scope: cellPngDec, cellKb / cellMouse, msg / OSK dialogs,
  cellSaveDataUserList*, FS AIO, cellFsGetFreeSize. The boot-time save list call passes no
  status / file callbacks; it must still succeed, or saves are never loaded.
- Middleware: a job manager on SPURS + Edge zlib / Edge Post, FIOS, Bink 1 movies, Scaleform
  front end (`/ui/screens/frontend/frontend.swf`), Lua 5.1 (plain sources next to the compiled
  ones), psarc packs (each with a byte-identical `*2` twin). Two SPURS instances run at once (the
  job manager and Insomniac's own `igPm`): SPURS thread ids must be unique across instances.

**SPU**
- Most streamed SPU job images are byte copies of code inside EBOOT.elf: build the SPU image list
  statically from the executable instead of relying only on run-time surveys.
- Some jobs are loaded at hundreds of different LS addresses: compile them position-independently
  and find them by their first words.
- The `igPm` job submit kicks the SPU by a plain store of an unchanged value to a reserved
  line; the waiting SPU must still see it (bump the line version and wake the waiter), or the
  second job never starts and the game's 5 s job timeout traps.
- DMA-completion interrupts must not fire immediately after an MFC command: the game's code
  clears the table the interrupt fills right after the DMA. Holding the interrupt back for a few
  hundred SPU instructions fixes a job manager assert; compiled SPU code must honour the same
  hold.
- DMA through the SPU thread LS window (0xF0000000 + n·0x100000) must reach the peer SPU's LS
  and signal registers.
- Hot SPU-dispatch costs that mattered: per-line code invalidation instead of whole-cache,
  skipping invalidation for DMA writes of identical bytes, a per-SPU candidate cache.
- When recompiling SPU code, key direct-call targets by the exact (image, start), never by a
  hash of them: a weak key sent calls into another program's function.

**RSX**
- Vertex programs branch: branch targets need the full 10-bit address (544-slot store), and a
  branch condition is tested whenever the instruction has one. Getting this wrong made loops run
  to a step limit (121 ms GPU per frame). Translate branching programs with one basic block per
  iteration, not one instruction per step.
- Colour and depth surfaces can live in **main memory** (DMA context 0xFEED0001); the deferred
  light buffer is one of them.
- R3 renders the next frame's depth before the flip: judge lighting by replaying **two consecutive
  captures together**.
- Fragment programs use if / else (`IFE`). Half-precision results must clamp to ±65504 as on the
  RSX (an overflow to infinity became NaN in the light buffer). Vertex colour outputs are clamped
  to [0, 1] by the RSX (heat-haze sprites rely on it).
- A texture remap can set BIASED together with gamma on the same channels: BIASED must skip the
  gamma channels.
- The sRGB output packer is method 0x1FEC (SET_SHADER_PACKER), set for most of each frame;
  encoding half exports to sRGB there, together with decoding gamma-flagged textures, gives the
  correct look. Each one alone is near black or washed out.
- Occlusion queries matter (flares through walls otherwise): report "visible" until a count
  arrives, and write a count only while its report slot is unchanged (the game reuses slots).
- Decals: the game renders small 16x16 lightmap crops on the GPU, compacts them with NV0039
  copies and also copies that heap on the CPU / SPUs. Small surfaces must be written back to
  guest memory after their fence, only while their memory is unchanged, and NV0039 copies must
  wait for pending write-backs of their source.
- The FIFO: the frame end jumps into a per-frame data ring for queued copies and jumps back at
  PUT; the ring is reused right after PUT moves. Read the word at PUT before publishing GET, and
  never re-target a jump out of that region by the idle-word rule.
- Frames over ~24,500 draws can exhaust a shader-visible descriptor ring: split the frame.
- Skipped draws while shaders compile show as missing textures: build a pipeline inventory and
  precompile at startup.

**Game patches and engine addresses (verify the code bytes first)**
- 30 fps limiter: vblank count at 0x00411000 (2.0 → 1.0 for 60); the time manager's minimum
  frame time at 0x012DAD6C (1/30 → 1/120), or cutscenes and timers run twice as fast at 60.
- Cutscenes at 30: a playing cinematic whose Lua definition takes the camera (playing list near
  0x011A3504, definitions near 0x01283090, flags +0x0A bit 0).
- Hero input update FUN_0017BCE8 (r31 = hero): before the pitch wrap / clamp, f31 / f30 hold the
  frame's pitch / yaw change in radians (hooks near 0x0017C0F8 and 0x0017C6B4). Add the mouse
  rotation there 1:1, times the game's zoom multipliers. Drop it in camera cinematics.
- Every level start goes through FUN_001BD660(level id, checkpoint index, ...): the hook point for
  starting any level and checkpoint in test runs. Level table at [[0x01058F10]+0x28].
- God mode / infinite ammo for test runs: hero damage scale 0x00F0857C, infinite ammo 0x0121E490.
  Writing these through a checkpoint restart crashed: release them at every level start.
- At 60 fps an animation blend start (FUN_006D9250) can run out of blend slots and fault: free the
  current tree with the game's own FUN_006D815C before taking the no-blend path.
- The igPm job wait (`sub_0082B3E0`) has a 5 s timeout that traps; on slow paths it should keep
  waiting instead.

**Testing**
- Automate headless runs: pad scripts with timed presses, a live command file (press, capture,
  dump), a status file with the hero position, and per-flip pacing logs. Judge performance on
  per-second fps in gameplay, never on a median, and never with a GPU readback of the live view
  in the frame path.
