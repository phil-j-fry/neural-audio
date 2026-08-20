# Fixtures

The project's two EEG test fixtures, replayed through the engine in place of live hardware to keep pipeline runs deterministic.

Two EEG recordings from the OpenBCI Ganglion prototype test data repository:
https://github.com/openbci-archive/Ganglion-Prototype-Data

Licensed MIT, Copyright (c) 2015 OpenBCI. The full text is in [LICENSE](LICENSE) in this directory. These files are **not** covered by the GPL-3.0 license that applies to the rest of this repository.


Files were renamed from the originals to remove spaces; contents are
byte-identical, so the hashes here match the files as downloaded.

Characterization and per-channel statistics: [docs/fixtures.md](../../docs/fixtures.md)

## 10-Seconds-Noise-Test-Ganglion.txt

A hardware noise recording — no brain activity, amplifier noise floor only.
The Null Case.

- Renamed to: `10-Seconds-Noise-Test-Ganglion.txt` (spaces removed)
- Original filename: `10 Seconds_Noise Test Ganglion.txt`
- Source: https://github.com/openbci-archive/Ganglion-Prototype-Data/blob/master/10%20Seconds_Noise%20Test%20Ganglion.txt
- SHA-256: `1e78a7ca25688fb028e3957ee0693ede0799e21c2970daf1d31028cc61c40557`
- 256 Hz, tab-separated, 12 columns, packet modulus 256, no timestamp column

## OpenBCI-Ganglion-RAW-eyes-open-closed.csv

A recording of a subject alternating eyes open and eyes closed.
Alpha blocking.

- Renamed to: `OpenBCI-Ganglion-RAW-eyes-open-closed.csv` (spaces removed)
- Original filename: `OpenBCI-Ganglion-RAW-eyes open_closed.csv`
- Source: https://github.com/openbci-archive/Ganglion-Prototype-Data/blob/master/Ganglion%20Sample%20Data/OpenBCI-Ganglion-RAW-eyes%20open_closed.csv
- SHA-256: `00a81b9778770d05bd56ba9eae72d397cfccd49688e3ad4d16ffc9a126f0f214`
- 200 Hz, comma-separated, 9 columns, packet modulus 255, wall-clock timestamp column