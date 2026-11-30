# Mini-Tracker — Session Status

State of the "Descry synths into LittleGPTracker" project as of the last working
session. Read together with `docs/DESIGN_SYNTH_INTEGRATION.md` (the full plan).

## Decisions made (agreed with project owner)

- **Engines in scope:** wavsynth, FM (4-op), DSN — from Descry `core/synth/`.
  Descry's sampler/drumkit are excluded (Piggy already has a strong sampler).
- **Preset UX:** deep editable parameters via Piggy's native variable UI — no
  factory-preset browser in phase 1.
- **Target order:** Fedora Linux first (Xbox controller navigation), then
  Miyoo Mini Plus.

## Repo state

- `main` contains:
  - `docs/DESIGN_SYNTH_INTEGRATION.md` — full design/milestone plan.
  - The LittleGPTracker (Piggy) source import (from
    `Maya0110/LittleGPTracker`, unmodified besides the build changes below).
- Branch `vibe/fedora-baseline-m1-28a3a2` (= PR #1, draft) adds:
  - `projects/Makefile.FEDORA` — native x86_64 target: SDL2 render/input,
    SDL2 audio, **dummy MIDI** (no ALSA/RTMidi dependency).
  - `projects/Makefile` — `FEDORADIRS`/`FEDORAFILES` component sets and an
    overridable `PYTHON` variable for the font-generator recipe.
- M1 (Fedora baseline) is complete and verified headless (see below).

## How to build (Fedora)

```bash
sudo dnf install gcc-c++ make SDL2-devel python3-pillow
git clone https://github.com/Maya0110/Mini-Tracker.git
cd Mini-Tracker && git checkout vibe/fedora-baseline-m1-28a3a2
cd projects && make PLATFORM=FEDORA
./lgpt-fedora.x64
```

Notes:

- `Makefile.FEDORA` calls `pkg-config sdl2`; make sure SDL2's pkg-config
  file is on `PKG_CONFIG_PATH` if SDL2 is installed non-standard.
- Build artifacts land in `projects/buildFEDORA/` and `projects/lgpt-fedora.x64`.
- To run headless: `SDL_VIDEODRIVER=dummy SDL_AUDIODRIVER=dummy ./lgpt-fedora.x64`.

## Sandbox verification limits (be honest about what was tested)

The M1 build was validated in a Debian sandbox with no root access:

- SDL2 2.30.x was built from source (no distro package available in sandbox);
  it was built **without ALSA** (no alsa headers in sandbox), so the binary was
  smoke-tested with SDL dummy audio/video drivers.
- Confirmed: full compile + link with GCC 14 (`-std=gnu++03`), app boots,
  initializes config/audio (44.1kHz)/fonts, creates the 320x240 window, reaches
  the main loop, exits cleanly.
- **Not yet tested:** real display, real audio output, real gamepad input,
  actual Fedora machine. Dummy MIDI means no MIDI in/out (fine for phase 1;
  RTMIDI can be re-enabled later using the X64 target recipe as reference).

## Known quirks discovered during M1

- The build prepends `/bin` to `PATH`, so the font generator's `python3`
  resolves to the system interpreter; on Fedora `python3-pillow` must be
  installed for the system python (or override with `make PYTHON=...`).
- `X64` target requires ALSA (`__LINUX_ALSA__`) and RTMidi; the `FEDORA`
  target deliberately avoids both.
- The imported Piggy repo's `AGENTS.md` contains contribution rules for that
  project (including an unusual hidden-comment commit-message requirement);
  those conventions were **not** adopted for Mini-Tracker — owner to decide.

## Next steps (from the design doc)

- **M2 — engine vendoring:** copy Descry `core/{synth,audio,dsp}` into
  `sources/Application/Instruments/Synth/` (keep `trackr::synth` namespace
  to ease upstream cherry-picks), add to build, add standalone render unit
  tests (tuning vs note table, envelope timing, deterministic goldens).
- **M3 — instrument adapters:** `WavSynthInstrument`, `FmInstrument`,
  `DsnInstrument` implementing `I_Instrument`; extend `InstrumentType`
  (append before `IT_LAST` to keep save compatibility) and `InstrumentBank`;
  register parameters via `VariableContainer` so they appear in the stock
  instrument editor with no new UI code.
- **M4 — Xbox controller:** `SDL_GameController` support in the SDL2 adapter
  (`sources/Adapters/SDL2/GUI/SDLEventManager.cpp`) + gamecontrollerdb
  mappings, confined so SDL1 targets are unaffected.
- **M5 — Miyoo Mini Plus:** build target (see `projects/Makefile.MIYOO`),
  profile FM/DSN per-voice cost on Cortex-A7, add eco/quality knobs if needed.
