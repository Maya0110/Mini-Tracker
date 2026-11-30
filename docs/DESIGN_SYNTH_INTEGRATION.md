# Mini-Tracker: Descry Synth Engines in LittleGPTracker — Design & Integration Plan

## Goal

Merge Descry's synth engines into LittleGPTracker (Piggy) as additional instrument
types, **preserving Piggy's UI/UX completely**. First target is Fedora Linux (x86_64,
SDL2) with Xbox controller navigation. Second target is the Miyoo Mini Plus.

## Scope (agreed)

- **Engines in:** wavsynth (wavetable), FM (4-op), DSN (analog-style dual-VCO voice).
- **Excluded:** Descry's sampler/drumkit (Piggy already has a strong `SampleInstrument`
  and sample pool) and Descry's sequencer/UI (Piggy's are retained).
- **Preset UX:** deep editable parameters surfaced through Piggy's native
  parameter-list UI (no factory-preset browser in phase 1).

## Source mapping

| Descry (source) | Purpose | Mini-Tracker (destination) |
| --- | --- | --- |
| `descry/core/synth/wavsynth.{h,cpp}`, `wavetable.{h,cpp}` | Wavetable oscillator + ADSR + unison/detune/spread | `sources/Application/Instruments/Synth/` |
| `descry/core/synth/fm.{h,cpp}` | 4-op FM, 8 algorithms, per-op ADSR/waveform | `sources/Application/Instruments/Synth/` |
| `descry/core/synth/dsn_synth.{h,cpp}` | Dual-VCO + Svf2 filter + 2 EG + 2 MG analog voice | `sources/Application/Instruments/Synth/` |
| `descry/core/audio/{fixed,voice}.{h,cpp}` | q15/q16 fixed-point DSP helpers, `Voice` base | `sources/Application/Instruments/Synth/Fx/` (vendored, `trackr::fx` namespace kept) |
| `descry/core/dsp/{filter,lfo}.h` | Svf2 filter, LFO/modulator (used by DSN) | `sources/Application/Instruments/Synth/Fx/` |

Vendored engine code stays in its own namespace/directory so upstream Descry changes
remain easy to cherry-pick.

## Architecture

### 1. Instrument adapters

Piggy instruments implement `sources/Application/Instruments/I_Instrument.h`:

- `Init()`, `Start(channel, note, flags)`, `Stop(channel)`,
  `Render(channel, fixed* buffer, size, flags)`, `ProcessCommand(...)`, `Purge()`, etc.

We add three thin adapter classes (one per engine):

- `WavSynthInstrument : I_Instrument`
- `FmInstrument : I_Instrument`
- `DsnInstrument : I_Instrument`

Each adapter:

- Owns a pool of Descry `Voice` instances (one per Piggy channel) and bridges
  `Start` → `note_on`, `Stop` → `note_off/cut`.
- Bridges Piggy's table/kitsystem commands to engine parameters where meaningful
  (e.g. cutoff, pitch, volume via `ProcessCommand`).
- Converts Descry's q15 mono/stereo render output into Piggy's interleaved
  stereo `fixed` buffers (simple << 16 shift; both are fixed-point).

### 2. Parameters via Piggy's variable framework

`I_Instrument` extends `VariableContainer`. Adding parameters is
`AddVariable(new Meta(...))` per parameter, matching how `SampleInstrument` exposes
its params — this is what gives us "deep editable params" in the stock Piggy
instrument editor with zero new UI code.

Parameter mapping (engine POD struct field ↔ Piggy variable):

- **Wavsynth:** shape, wavetable slot, size/PW, A/D/S/R, unison, detune, spread.
- **FM:** algorithm (0–7), feedback, master volume, per-op (ratio, level, A/D/S/R,
  waveform SIN/TRI/SAW/SQR).
- **DSN:** octave, portamento, VCO1 wave/PW, VCO2 wave/semitone/detune/sync,
  balance, filter cutoff/reso/type/drive, EG1/EG2 ADSR, MG1/MG2 rate/depth/shape,
  mod routing amounts, volume.

`InstrumentType` enum gains `IT_WAVSYNTH`, `IT_FM`, `IT_DSN` (appended before
`IT_LAST` to keep save compatibility). `InstrumentBank` factory extended accordingly.
Persistency: existing per-instrument variable save/load covers the adapters; the
underlying engine param structs are rebuilt from variables on `Init()`, so no new
serialization format is introduced.

### 3. Sample-rate and DSP compatibility

- Descry engines are fixed-point (q15 audio, q16 control) with
  sample-rate-parameterized pitch tables (`note_to_phase_inc(note, sample_rate)`),
  so they are not locked to the 3DS's 32 kHz. The adapters pass Piggy's render
  sample count and rate through; we verify tuning/aliasing at 44.1 kHz on desktop.
- `warmup_*()` LUT builders (one per engine) are called once at app start, off the
  realtime path, mirroring Descry's own startup behaviour.

### 4. Xbox controller support (Fedora build)

- Target the **SDL2 adapter** (`sources/Adapters/SDL2`), used by the existing
  `Makefile.X64` target — the SDL1 adapter and its `SDL_EnableUNICODE` joystick
  path stays untouched for other platforms.
- Extend the SDL2 event manager to use `SDL_GameController` + gamecontrollerdb
  mappings so an Xbox pad is auto-recognized, then map to the same
  `KeyboardControllerSource`/joystick event semantics Piggy already uses
  (d-pad, A/B/X/Y, shoulders/triggers as modifiers — matching the established
  handheld button mapping so no new UI bindings are needed).
- Analog sticks optionally emulate cursor for menu navigation; triggers can act
  as pitch-bend/mod on the virtual keyboard if desired (config-gated).

### 5. Miyoo Mini Plus (phase 3)

Piggy already ships Miyoo builds (`projects/Makefile.MIYOO`, plus RG35XXPLUS as a
close ARM/SDL2 cousin). Since the engines are core-level instruments with no
platform assumptions, the port is a build-target exercise plus performance work:

- Profile per-voice cost of FM (4 ops) and DSN (2 VCO + Svf2 + 4 modulators) on
  the Cortex-A7; if needed, add a config-gated "eco" mode (control-rate block 32
  instead of 16, reduced unison voices).
- Reuse the SDL2 gamepad mapping work for the Mini's native buttons.

## Build & delivery plan

1. **M1 — Fedora baseline.** Reproduce stock Piggy `Makefile.X64` build on Fedora
   (SDL2, RTMidi, ALSA). Deliverable: running `piggy` binary.
2. **M2 — Engine vendoring.** Copy Descry `synth/`, `audio/`, `dsp/` cores into
   `sources/Application/Instruments/Synth/`, compile as part of the Piggy build,
   standalone render unit tests (tuning, envelope, known-preset outputs).
3. **M3 — Instrument adapters.** `I_Instrument` adapters + `InstrumentType` +
   `InstrumentBank` wiring + variable registration + save/load. Instruments appear
   in the stock instrument editor.
4. **M4 — Xbox controller.** `SDL_GameController` support in the SDL2 adapter,
   mapping doc, test checklist on Fedora.
5. **M5 — Miyoo Mini Plus.** Build target + profiling + tuning of CPU-heavy
   engines; release packaging.

## Risks / open questions

- **CPU on Miyoo:** FM & DSN are the heavy ones; mitigations planned (M5).
- **q15 → Piggy `fixed` conversion clipping:** confirm headroom conventions in
  Piggy's mixer (it sums instruments in `fixed`).
- **Table command coverage:** which Piggy per-step FX commands (filter cut, pitch,
  volume slides) the adapters support in phase 1 — start with the common subset
  (`VOL`, `CUT`, `PITCH`, `HOP/SLIDE`), expand later.
- **SDL1 vs SDL2 divergence:** keep changes confined to SDL2 so other targets
  (PSP, older handhelds) are unaffected.

## Verification

- Unit: engine render tests (tuning accuracy vs note table, envelope timing,
  deterministic goldens) run on host.
- Integration: manual smoke on Fedora — create instrument of each new type, edit
  params in UI, play notes via keyboard and Xbox pad, save/reload project.
- Regression: stock `SampleInstrument`/MIDI behaviour and old project files load
  unchanged.
