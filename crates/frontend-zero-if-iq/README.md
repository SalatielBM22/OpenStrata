# `crates/frontend-zero-if-iq/` — Layer 3 Direct-Conversion Quadrature (`I/Q`) Front-End Template `[WIP]`

* **License:** `Apache-2.0` (`LICENSING.md` / `REUSE.toml`).
* **Attributes:** `#![no_std]`, `#![forbid(unsafe_code)]`.
* **Hardware Topology:** Tayloe Quadrature Sampling Detector (QSD) or direct-conversion I/Q RFIC (`MAX2837`, `AD9361`) outputting analog `I` and `Q` baseband channels (`IfArchitecture::ZeroIfQuadrature`, $f_{\text{IF}} = 0\text{ Hz}$) into a dual-channel ADC.
* **DSP Pairing:** Automatically enables `IqImbalanceDcCorrector` in `crates/sdr-dsp` and configures `ddc_core_top.sv` for complex `I/Q` ingress.
