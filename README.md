# Neural Audio

A Python engine that replays prerecorded EEG, turns it into a set of
bounded control values, and sends them over OSC to a Max for Live device that
exposes them as mappable Ableton parameters.

`EEG → Neural Audio Engine → OSC → Ableton via M4L`

The target is an instrument, not a measurement device. The modulation source is
the user, and the shaping and constraints are user-controlled.
0.0.1 makes no claim to read minds or decode intent.

## Why?

So a producer can drive modulation in Ableton Live from their own physiological state, not automation, an LFO, or random generator.

## Status

`Early` - The two fixtures are [measured](docs/fixtures.md) and the core types
are defined. OSC output is verified end-to-end: a synthetic test signal reaches
the Max device and is received correctly. The parser, processing stages, and 
M4L → Ableton parameter mapping are not written yet.

`Ready` - `scripts/characterize_fixture.py`, reproduces the per-channel
statistics.

## Layout

`docs/` - the architecture, fixture characterization, decision records
`m4l/` - the Max for Live device
`neural_audio/` - the engine
`scripts/` - measurement tools (not engine code)
`tests/fixtures/` - (2) EEG recordings from OpenBCI


## Install

Requires Python 3.11+.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -e .
```

## Fixtures

Currently 2 - Both come from OpenBCI's Ganglion prototype test data
_see [tests/fixtures/README.md](tests/fixtures/README.md) for sources and hashes_

**10-Seconds-Noise-Test-Ganglion**
- A **hardware noise recording** with no brain activity
- The null case - a concrete definition of "nothing" for validation.

**OpenBCI-Ganglion-RAW-eyes-open-closed**
- The other is an **eyes open / eyes closed recording**
- Alpha blocking: 8–12 Hz power rises when the eyes close. That effect is the
  correctness test for the whole pipeline. If the engine cannot recover it,
  nothing downstream is trustworthy.


## Characterizing the fixtures

```bash
python scripts/characterize_fixture.py tests/fixtures/10-Seconds-Noise-Test-Ganglion.txt --delimiter tab
python scripts/characterize_fixture.py tests/fixtures/OpenBCI-Ganglion-RAW-eyes-open-closed.csv --delimiter comma
```

This reproduces the per-channel statistics recorded in
[docs/fixtures.md](docs/fixtures.md), so the claims made there about DC offsets
and per-channel variation can be checked and validated.

## Documentation

- [docs/architecture.md](docs/architecture.md) — the pipeline stages and boundaries
- [docs/fixtures.md](docs/fixtures.md) — structure and properties of both recordings
- [docs/adr/](docs/adr/) — decision records
- [m4l/README.md](m4l/README.md) — the device and OSC wire format
- [tests/fixtures/README.md](tests/fixtures/README.md) — fixture provenance, hashes, and license terms
- [Wiki](https://github.com/phil-j-fry/neural-audio-wiki) — further explanations and project background


## License

Copyright (C) 2026 <@phil-j-fry>

This program is free software: you can redistribute it and/or modify it under
the terms of the GNU General Public License as published by the Free Software
Foundation, either version 3 of the License, or (at your option) any later
version. See [LICENSE](LICENSE) for the full text.

This applies to everything in this repository, including the Max for Live device
at `m4l/NeuralAudio.amxd`, which cannot carry a license header.

The EEG recordings in `tests/fixtures/` are third-party data and are not covered
by this license — see [tests/fixtures/README.md](tests/fixtures/README.md) for
their provenance and terms.