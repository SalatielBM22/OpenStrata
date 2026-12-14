# `hardware/` — Analog Front-End, Schematics, BOM & Bench Metrology `[WIP]`

* **License:** `CERN-OHL-W-2.0` (CERN Open Hardware Licence Version 2 — Weakly Reciprocal; see `LICENSING.md` / `REUSE.toml`).

Contains all non-code hardware engineering artifacts for the RF analog front-end, post-SAW buffer, dedicated ADC clock distribution, and physical pinout verification logs.

## Planned Contents
* `tuner-fi12xx-pinout-log.md` — Continuity mapping of the 10 can-tuner pins on the `SAA7130HL` donor PCI board (`SDA`, `SCL`, `CVBS`, `AF`, `AGC`, `+5 V`, `GND`, and `$V_{tune}$` 5 V vs. 33 V verification).
* `schematics/` — KiCad schematics for:
  * Post-SAW `EPCOS M1967D` RF buffer/LNA (~15–20 dB gain, impedance-matched 50 Ω output).
  * 3.3 V $\leftrightarrow$ 5 V I2C level shifter + controlled RF AGC bias stage.
  * Dual-stage RC low-pass filter for external 32–33 V `$V_{tune}$` (if required by physical tuner audit).
  * Low-jitter 36/40 MHz XO clock fanout to `AD9226` and `iCESugar-Pro v1.3` / `Colorlight i9+` clock inputs.
* `bom.csv` — Verified Bill of Materials with part numbers and tolerances.
* `measurements/` — VNA / spectrum / oscilloscope logs with JCGM GUM uncertainties.
