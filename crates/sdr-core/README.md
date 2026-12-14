# `crates/sdr-core/` — Layer 0 & 1 Contracts, Vocabulary & Ports `[WIP]`

* **License:** `Apache-2.0` (`LICENSING.md` / `REUSE.toml`).
* **Attributes:** `#![no_std]`, `#![forbid(unsafe_code)]`.
* **Architectural Role:** Guarantees **zero receiver lock-in** (`ADR-0006`) and **zero host/FPGA lock-in** (`ADR-0001`).

## Planned Responsibilities
* **Validated Physical Newtypes:** `FrequencyHz`, `SampleRateHz`, `GainDb`, `NyquistZone`, `IqSample<T>`.
* **Receiver-Agnostic Front-End Contracts:**
  * `IfArchitecture` enum (`DirectRf`, `SuperhetRealIf`, `LowIf`, `ZeroIfQuadrature`).
  * `FrontendCapabilities` descriptor (`rf_min_hz`, `rf_max_hz`, `pll_step_hz`, `if_architecture`, `gain_topology`, `PassbandCalibration`).
  * `RfFrontend` port trait implemented identically by direct-sampling HF, salvaged TV tuners, Low-IF RFICs, Zero-IF quadrature front-ends, or mock test sources.
  * **`HybridTuningPlanner`:** Automatically splits any requested `rf_center_hz` into `(coarse_lo_hz, fine_nco_hz, is_spectrum_inverted)` across arbitrary PLL step sizes and Nyquist zones.
* **Core System Ports:** `DdcEngine`, `IqStreamSource`, `ControlBus`, `SignalStage<In, Out>`.
* **Canonical Errors & Wire Codecs:** `#[non_exhaustive]` errors implementing `core::error::Error`, plus **ANSI/VITA 49.2-2017** (`vita49`) and **Postcard** control schemas.
