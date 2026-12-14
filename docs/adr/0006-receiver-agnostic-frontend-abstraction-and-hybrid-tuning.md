# ADR-0006: Receiver-Agnostic RF Front-End Abstraction and Hybrid Tuning Planner

* **Status:** Accepted
* **Date:** 2026-12-14
* **Deciders:** SalatielBM22 (OpenStrata)

## Context

OpenStrata's initial hardware bring-up uses a salvaged FI12xx-class TV can tuner (`EPCOS M1967D` VSB SAW filter + `TDA9800T`, ~41.25–45.75 MHz IF, 50/62.5 kHz I2C PLL steps, external RF AGC). However, a genuinely open-source SDR architecture **must not** hardcode assumptions from one specific tuner board into its DSP core, FPGA datapath, or host control plane.

Different contributors will pair OpenStrata with radically different RF front-ends:
1. **Direct RF Sampling (0–30 MHz HF):** Passive anti-aliasing LPF + ADC directly on antenna (no LO, no tuner IC, no IF offset).
2. **Superheterodyne Real-IF Tuners:** Salvaged TV can tuners (`FI12xx`, ~43.5 MHz VSB IF) or discrete IF strips (10.7 MHz / 21.4 MHz / 45 MHz) with coarse PLL steps and non-flat SAW passbands.
3. **Low-IF Integrated RFICs:** Tuners such as Rafael Micro `R820T2`/`R860` or `Si473x` outputting a real Low-IF (e.g., 3.57–5.0 MHz) with fine fractional-N PLL resolution and multi-stage programmable gain.
4. **Zero-IF / Quadrature Baseband Front-Ends:** Tayloe Quadrature Sampling Detectors (QSD) or direct-conversion transceivers (`MAX2837`, `AD9361`) outputting analog `I` and `Q` channels at $f_{\text{IF}} = 0\text{ Hz}$, requiring dual-channel ADC capture and I/Q gain/phase imbalance + DC-offset correction rather than single-channel real IF downconversion.
5. **External Pre-Digitized IQ Streams:** USB/network SDRs (`RTL-SDR`, `HackRF`, `SoapySDR`, or remote `VITA-49.2` servers) entering directly at Layer 2 (`crates/sdr-dsp`), bypassing both RF tuner drivers and FPGA gateware.

## Decision

1. **Declarative `FrontendCapabilities` Descriptor (`crates/sdr-core`):**
   Every `RfFrontend` implementation exposes a static or probed `FrontendCapabilities` struct specifying:
   * `rf_min_hz` / `rf_max_hz` and `pll_step_hz` (`0` for direct sampling),
   * `if_architecture`: `DirectRf`, `SuperhetRealIf { if_center_hz, usable_bw_hz, high_side_lo }`, `LowIf { if_center_hz, usable_bw_hz }`, or `ZeroIfQuadrature { usable_bw_hz }`,
   * `gain_topology`: `None`, `AnalogAgcBias`, or `DiscreteStages`,
   * `calibration_profile`: reference to a `PassbandCalibration` descriptor.
2. **Deterministic `HybridTuningPlanner` (`crates/sdr-core`):**
   Instead of leaking tuner step size or Nyquist-zone inversion math into applications, `HybridTuningPlanner` takes `(requested_rf_hz, FrontendCapabilities, adc_sample_rate_hz)` and computes:
   * `tuner_target_hz` (quantized to `pll_step_hz`, or `None` for `DirectRf`),
   * `nco_offset_hz` (exact residual frequency shift programmed into the FPGA `NCO_FTW` for sub-Hertz tuning),
   * `is_spectrum_inverted` (combining LO side-injection parity with Nyquist-zone parity $k = \lfloor 2 f_{\text{IF}} / f_s \rfloor + 1$).
3. **Generic `PassbandEqualizer` & `IqImbalanceCorrector` (`crates/sdr-dsp`):**
   Remove all hardcoded references to `EPCOS M1967D` from Layer 2 DSP algorithms. `crates/sdr-dsp` provides a generic `PassbandEqualizer` `SignalStage` driven by arbitrary `PassbandCalibration` FIR taps (synthesized offline via Householder-QR WLS / IRLS / Filip Remez from any measured or datasheet passband curve), plus a blind/calibrated `IqImbalanceDcCorrector` `SignalStage` for `ZeroIfQuadrature` front-ends.
4. **Equal-Footing Front-End Crates (`crates/frontend-*`):**
   Organize front-end drivers as independent, optional Layer 3 crates (`driver-tuner-fi12xx`, `frontend-direct-hf`, `frontend-r820t`, `frontend-zero-if-iq`), treating the salvaged TV tuner strictly as **Reference Bring-Up Hardware #1 (Low-BOM Salvaged Profile)**.
5. **Dual-Ingress Support in `rtl/core/`:**
   Parameterize `ddc_core_top.sv` via SystemRDL `CTRL` mode bits to accept either **1-channel real IF/RF samples** (`Q_in = 0` into `ddc_nco_cordic`) or **2-channel quadrature I/Q samples** (`ZeroIfQuadrature`), keeping the AXI4-Stream CIC, compensation FIR, Gray FIFO, and stream framer identical.

## Consequences

* **Positive:** Any contributor can build OpenStrata with an HF antenna + ADC, a Tayloe QSD mixer, an `R820T2`, a salvaged TV tuner, or zero RF hardware (`VITA-49` / file playback) without modifying `sdr-core`, `sdr-dsp`, or `rtl/core/`.
* **Negative:** Requires maintaining a clean profile schema (`spec/frontend-profile-schema.md`) and supporting both real and complex ingress modes in `ddc_core_top.sv`.
* **Mitigation:** Validate all four `IfArchitecture` modes in host `cargo test` (`HybridTuningPlanner` property tests) and `Cocotb` RTL testbenches from Day 1.
