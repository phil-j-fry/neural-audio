# Neural Audio Platform

A Python engine that replays prerecorded EEG, produces bounded control values,
and sends them over OSC to a Max for Live device that exposes them as mappable
Ableton parameters.

Milestone 0.0.1 answers one question: can prerecorded consumer EEG be turned
into stable, musically useful control signals inside Ableton Live? It is a
plumbing proof. It is not required to be scientifically meaningful or musically
good.

Read `docs/architecture.md` for the pipeline shape and `docs/adr/` before
changing any data contract, protocol, or boundary.

## How to work here

**Think before coding.** State assumptions explicitly. If there are multiple
interpretations, present them — don't pick silently. If something is unclear,
stop and name what's confusing. If a simpler approach exists, say so.

**Simplicity first.** Minimum code that solves the stated problem. No
speculative features, no abstractions for single-use code, no configurability
that wasn't asked for, no error handling for impossible states.

**Surgical changes.** Touch only what the task requires. Don't improve adjacent
code, comments, or formatting. Match existing style even where you'd do it
differently. Do remove imports and variables that *your* change orphaned.

**Verify, don't assume.** Turn tasks into checkable goals. "Add validation"
means "write tests for invalid input, then make them pass."

## Invariants

Cheap to honor, expensive to retrofit.

**Blocks, not samples.** The pipeline unit is `SignalBlock` — shape `(channels,
samples)`. `(ADR-0001)` 

**Channel count is never hardcoded.** No `tuple[float, float, float, float]`
anywhere. Arity lives in `SourceMetadata`. `(ADR-0007)`

**The file's packet index is not a sequence number.** It wraps. Synthesize a
monotonic counter; keep the file's index only as a continuity check. Never
hardcode the modulus, never validate the index as monotonic. `(ADR-0002)`

**Never collapse a gap.** A dropped packet's time position is preserved — record
where the gap is and leave the hole. Ingestion detects and marks; it does not
repair. `(ADR-0006)`

**No fixed absolute amplitude scaling.** Remove DC, then scale against a
per-channel range estimate. Any fixed µV window produces a flatline.
`(ADR-0003)`

**Scale is frozen; center adapts.** A continuously-adapting normalizer produces
full-range organic-looking output from pure noise. `(ADR-0004)`

**Sample rate comes from the file's header, never a constant.** Time-based
quantities are expressed in seconds and converted at the point of use.
`(ADR-0005)`

**One OSC message per frame, version in the address.**
`/neural/v1/frame <seq> <t> <v1..vN>`. Separate datagrams admit torn frames. The
version is a path segment so `route` rejects a mismatch before any value is
unpacked. See `m4l/README.md`.

**Never write Live parameters with `set value`.** Modulation goes through
`live.remote~`, which is non-destructive. See `m4l/README.md`.

**Protocols, not base classes.** `typing.Protocol` for source and output
contracts. Sources are iterators — EOF is `StopIteration`, not a sentinel.

**Role-based names only.** `RecordingParser`, `RecordingSource`,
`PlaybackClock`. No `Ganglion*`, `BrainBit*`, or `OpenBCI*` outside a single
adapter module.

## Scope

Do not add, propose, or leave hooks for: BrainFlow, LSL, XDF, EDF, BIDS, MNE,
live hardware, GUI, band-power features, filtering beyond DC removal, artifact
detection, calibration, ML, training, or anything community-related.

Each was considered and deferred. If one seems necessary, raise it — don't
implement it.

**Do not copy from the MediaPipe Object OSC repository.** It has no explicit
license. That is unverified and treated as true until it is checked — no code,
no patch structure, no layout.

## Structure

`docs/` architecture, fixtures, decision records
`fixtures` live in tests/fixtures/ (read-only, never modified)
`neural_audio/` the engine — flat; stages are boundaries, not files
`scripts/` measurement tools, not engine code
`tests/` pytest
`m4l/` the Max for Live device


Flat until it hurts. One `processing.py`, not `scaling.py` + `smoothing.py` +
`clamping.py`. Split a module when it exceeds ~300 lines, not in anticipation.

Spike and throwaway code lives outside this repo. It is not engine code, and the
engine never imports it.

## The device

`m4l/NeuralAudio.amxd` is a binary, and needs rules the rest of the repo doesn't.

**Never rename it.** Live sets reference devices by filename, so a rename orphans
the device in every set that already loaded it. Versions are git tags. `(D-21)`

**It ships unfrozen** while it depends only on objects built into Max. Freezing
becomes mandatory the moment it gains a real external dependency — a JavaScript
file, a `.maxpat` abstraction, a `bpatcher`, an embedded asset, a third-party
external. A `p` subpatcher does not trip that; an abstraction does. `(D-19)`

**Git cannot diff or merge it.** Commit messages are the only textual record of
what changed, so they describe the change, not the file. `(D-21)`

**Max saves it into the Ableton library, not into this repo.** After editing, copy
it to `m4l/NeuralAudio.amxd` before committing — a stale committed device is
invisible until someone loads the wrong version.

## Conventions

- Python 3.11+, type hints on public functions
- `numpy` for sample data; no pandas
- Standard library elsewhere unless there's a reason
- `ruff` for lint and format
- Markdown in this repo is hard-wrapped at 80 columns
- Malformed rows: skip, log with row number, continue — check raw field count
  before channel reduction. Raise only on structural problems the header can't
  resolve.

## Testing

Determinism is the headline property. Two runs over the same fixture must
produce byte-identical `ControlFrame` sequences — hash the output and assert it.

Fixtures are read-only. Never modify a file in `tests/fixtures/`.

Two behavioral tests worth keeping green from the start:

- Output values move on the eyes fixture — they do not pin to a rail or sit
  flat. This is the regression test for ADR-0003.
- Replay completes in wall-clock duration ±2% with no cumulative drift. Schedule
  against an absolute deadline, not repeated `sleep(dt)`.

## Fixture traps

Full measured properties are in `docs/fixtures.md`. The operational points:

- **Two fixtures, six differences** — delimiter, column count, header length,
  rate, modulus, timestamp column. One adaptive parser handles both; that
  difference is the test that the parser isn't hardcoded.
- Files may have **no trailing newline**, and one file's last row is
  **truncated** — skip and log it.
- Header lines start with `%`. Read them until they stop — don't hardcode a
  header-line count.
- Which columns are dummy differs per file. Keep the EEG columns the header
  declares as **neutral slots**, drop the rest, claim no channel identity.
- The **noise fixture has no brain activity**. It is the null case and cannot
  produce an audible result. The **eyes fixture** has confirmed alpha blocking
  and is the one for audible tests.