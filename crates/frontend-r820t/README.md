# `crates/frontend-r820t/` — Layer 3 Low-IF Integrated RFIC Driver Template (`R820T2`/`R860`) `[WIP]`

* **License:** `Apache-2.0` (`LICENSING.md` / `REUSE.toml`).
* **Attributes:** `#![no_std]`, `#![forbid(unsafe_code)]`.
* **Bus Contract:** Generic over `embedded_hal::i2c::I2c`.
* **Hardware Topology:** Integrated Low-IF silicon tuner (`IfArchitecture::LowIf`, e.g., `if_center_hz = 3.57–5.0 MHz`, fractional-N PLL synthesizer, multi-stage LNA/Mixer/VGA gain control) paired with a low-cost 10–20 MSPS ADC.
