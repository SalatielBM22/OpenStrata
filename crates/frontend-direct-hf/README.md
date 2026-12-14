# `crates/frontend-direct-hf/` — Layer 3 Direct HF Sampling Front-End (0–30 MHz) `[WIP]`

* **License:** `Apache-2.0` (`LICENSING.md` / `REUSE.toml`).
* **Attributes:** `#![no_std]`, `#![forbid(unsafe_code)]`.
* **Hardware Topology:** Passive anti-aliasing low-pass filter (`0–30 MHz`) + optional step attenuator/LNA feeding the ADC directly without an analog frequency converter (`IfArchitecture::DirectRf`, `pll_step_hz = 0`).
* **Role:** Proves OpenStrata works out-of-the-box with **zero tuner IC**; all tuning is delegated by `HybridTuningPlanner` directly to the FPGA's 32-bit `NCO_FTW`.
