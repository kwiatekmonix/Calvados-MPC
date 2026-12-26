# Calvados

**[Paczka do instalacji na MPC](release/Calvados_1.1.0_MPC.zip)** · **[Paczka DAW (Windows, Linux)](release/Calvados_1.1.0_DAW.zip)** · **[Instrukcja obsługi (PL)](INSTRUKCJA.md)** · MIT

Guitar speaker cabinet for the Akai MPC (insert effect), with a sustain control. By Ml Dean.

![screen](screen.png)

| Control | What it does |
|---|---|
| Cab | 1x8, 1x12, GB (4x12, Greenback style), V30 (4x12, Vintage 30 style) |
| Mic Edge | microphone position: 0 = center (bright), 10 = edge (dark) |
| Distance | 0 = close to the grille (more bass) |
| Sustain | lifts the decaying part of a note; 0 = off |
| Low Cut / High Cut | trim the lows and highs |
| Level | output level |
| Blend | parallel mix: 0 = untouched input, 100 = cabinet only (default) |

The cabinets are synthesized (chains of biquad filters tuned by hand). No impulse responses are used, and they are not
exact copies of any real cabinet. Put it after a distortion or a preamp, for example [Cider](https://github.com/kwiatekmonix/Cider-MPC).

Tried on a first generation MPC Live: it works, about 2% of one core.
Build with the [MPC Plugin SDK](https://github.com/inmusic-software/mpc-plugin-builder-sdk): put this folder in its `plugins/` as `Calvados`, then run `tools/build.py plugins/Calvados`.
