# RA Assistant

**Find achievement candidates for [RetroAchievements](https://retroachievements.org) sets by watching a game's RAM.**

Drop a ROM on the window. RA Assistant runs it in a RetroArch (libretro) core, records how the
system RAM changes while the game runs, and proposes **achievement ideas** — each with ready-to-edit
[RAScript](https://github.com/Jamiras/RATools) (for RATools) and the raw RetroAchievements condition
format.

It is a helper for achievement developers. It automates the tedious part of "RAM digging" and
hands you drafts to validate by playing. **It does not publish anything and does not replace a
developer.**

![RA Assistant screenshot](docs/screenshot.png)

> Unofficial tool. Not affiliated with or endorsed by RetroAchievements or the libretro/RetroArch
> projects. No ROMs or cores are included — bring your own.

---

## Features

- **Drag & drop a ROM**; the system is detected from the extension and an MD5 is shown.
- **Works with RetroArch cores**: auto-detects your `cores` folder, or point it at any
  `*_libretro.dll` / `.so` / `.dylib`.
- **Two modes**
  - *Analyze automatically*: a bot presses buttons for N seconds of game time (runs much faster
    than real time) — good for a first map of the RAM.
  - *Play and analyze*: you play with the keyboard while the RAM is recorded — much better results,
    because real in-game events happen.
- **Finds and classifies** rising/falling counters, timers, flags and discrete states, in 8-bit and
  16-bit (little- and big-endian) form.
- **Noise filtering** for the usual false positives: boot-time RAM garbage, buffer fills/copies,
  free-running frame counters and RNG, and 16-bit pairs without a consistent carry.
- **Groups arrays** (entries at a fixed address stride) and identical mirrors into one row.
- **Exports** `<rom>.rascript`, `<rom>_notes.txt` (code-note suggestions) and `<rom>_analysis.json`,
  or copies all RAScript to the clipboard.
- Each idea lists **cautions** taken from the developer documentation (single-condition
  achievements, demo mode, passwords/cheats, "entering a stage" achievements, …).
- Core crashes during automatic analysis cannot take the window down (the analysis runs in a
  separate process).

## Download

Prebuilt executables are produced by the **Build executables** GitHub Actions workflow
(Windows, Linux, macOS). Open the *Actions* tab, run the workflow, and download the artifact for
your system. See [Building](#building) to build it yourself.

## Quick start

1. Install [RetroArch](https://www.retroarch.com/) and download the core for your console
   (for example `gambatte` for Game Boy, `fceumm` for NES, `snes9x` for SNES,
   `genesis_plus_gx` for Mega Drive).
2. Start `RAAssistant`.
3. Drag your ROM onto the window. If no core is found, click **Cores folder…** and choose
   RetroArch's `cores` directory (or **Choose core…** for a single file).
4. Click **Analyze automatically**, or **Play and analyze…** and click *Stop and analyze* when done.
5. Select a row to see the details, the RAScript, the raw conditions and the cautions.
6. **Export** the files, or **Copy RAScript**.

**Keys in play mode:** arrows = D-pad · `X` = A · `Z` = B · `S` = X · `A` = Y · `Enter` = Start ·
`Shift`/`Backspace` = Select · `Q`/`W` = L/R · hold `Tab` = turbo.

## What it detects

For every byte (and pair of bytes) that changed during the session:

| Type | Pattern in RAM | Generated idea |
|---|---|---|
| Rising counter | only goes up, in discrete steps | "reach X": `value >= X && prev(value) < X` |
| Falling counter | only goes down | "drop to X" (lives/health: check it is a real challenge) |
| Timer | regular +1 steps | "reach X" (needs menu/demo protection) |
| Flag | two values (0/N) | "changed from A to B" |
| Discrete state | a handful of small values | "entered state X" (needs an extra condition) |

Confidence (0–100) is a heuristic score. It favours monotonic counters with a modest number of
events and penalises resets, wrap-arounds and very frequent changes.

## Limitations — please read

- **It is a heuristic.** It sees how bytes behave, not what they mean. A "rising counter" may be a
  score, a distance or a clock. The "guess" column is only a guess.
- **Addresses are offsets into the system RAM the core exposes**
  (`RETRO_MEMORY_SYSTEM_RAM`, or the core's memory map). RetroAchievements uses its own
  per-console address map, which can have offsets or byte-order differences (for example on
  Mega Drive). **Always confirm every address in the Memory Inspector** of RALibRetro /
  RAIntegration.
- **The automatic bot is a weak player.** It usually gets past menus but does not play well, so it
  rarely reaches meaningful events. Use *Play and analyze* for real results. On a real game the
  automatic mode still returns a lot of noise (hundreds of candidates; the top 80 are shown).
- Generated titles/descriptions are **placeholders** (RetroAchievements requires clear, unique
  English titles). Protection logic (PauseIf/ResetIf, demo mode, cheats) is **yours to write**; the
  tool only reminds you.
- Flags whose only values are `0x00`/`0xFF` are treated as buffer fills and ignored.
- **Cores that need hardware rendering** (OpenGL/Vulkan) are not supported. Disc-based systems
  work only if the core accepts the file you pass (`.cue`/`.chd`); the MD5 shown is only
  meaningful for cartridge ROMs.
- Check that the core you use is on the list of cores RetroAchievements supports:
  <https://docs.retroachievements.org/developer-docs/libretro-core-support.html>.
- To publish a set you still need to follow the RetroAchievements process (approved plan, game
  claim, code review):
  <https://docs.retroachievements.org/developer-docs/how-to-become-an-achievement-developer.html>.

## Command line

```
RAAssistant --list-cores
RAAssistant --rom game.gb --core C:\RetroArch\cores\gambatte_libretro.dll --seconds 180 --out output
```

Without `--core`, a recommended core for the ROM's system is picked automatically.
`RAAssistant --help` shows all options.

## Building

Requires Python 3.10+.

| Platform | Command | Result |
|---|---|---|
| Windows | double-click `build.bat` | `dist\RAAssistant.exe` |
| Linux / macOS | `./build.sh` | `dist/RAAssistant` |
| Any (no install) | run the **Build executables** workflow on GitHub | artifacts for all three |

The result is a single file of roughly 90 MB (it bundles Qt).

Run from source without packaging:

```
pip install -r requirements.txt
python run.py
```

## Tests

```
sh tests/make_fake.sh
```

Compiles a fake libretro core (needs `gcc`) that simulates a small game with known counters,
flags and a timer, then drives the GUI headlessly (`QT_QPA_PLATFORM=offscreen`): automatic analysis,
keyboard play mode, and export. It has been run on Linux only. In addition, the tool was
exercised manually with real cores built from source — Gambatte (Game Boy) and FCEUmm (NES) —
on Linux.

## Project layout

```
run.py                          entry point (GUI without arguments, CLI with arguments)
ra_assistant/libretro_host.py   libretro host via ctypes (loads the core, runs frames, reads RAM)
ra_assistant/session.py         input bot and RAM recording
ra_assistant/analyzer.py        heuristics and idea generation
ra_assistant/exporter.py        RAScript, code notes, JSON
ra_assistant/rominfo.py         system/hash detection and core discovery
ra_assistant/gui.py             interface (PySide6 / Qt)
tests/                          fake core + headless GUI test
```

## How it works

1. A tiny libretro frontend (`ctypes`) loads the core, feeds it a joypad state each frame and reads
   the core's system RAM after every few frames.
2. The first ~2 seconds are discarded (RAM starts as garbage).
3. For each byte that changed, the analyzer computes the number of changes, rises/falls, distinct
   step sizes, distinct values and whether it changes in lock-step with many other bytes (block
   writes). Bytes are then classified and ranked; 16-bit counters are detected by a consistent carry
   from the low byte to the high byte.
4. Each candidate gets achievement ideas with RAScript and raw conditions, plus cautions.

## Contributing

Issues and pull requests are welcome — especially sample sessions where the heuristics produce
noise or miss a real variable. Please do not attach ROMs.
