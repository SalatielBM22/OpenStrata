# `crates/sdr-dsp/` — Layer 2 Composable Real-Time DSP Kernel `[WIP]`

* **License:** `MPL-2.0` (`SPDX-License-Identifier: MPL-2.0`).
* **Attributes:** `#![no_std]`, `#![forbid(unsafe_code)]`, strictly `no_alloc` on all processing paths.
* **Research Specification:** Governed by [`docs/dsp/advanced-dsp-research.md`](../../docs/dsp/advanced-dsp-research.md), [`ADR-0005`](../../docs/adr/0005-modern-dsp-architecture-and-physics-vs-inference-boundary.md), and [`ADR-0006`](../../docs/adr/0006-receiver-agnostic-frontend-abstraction-and-hybrid-tuning.md).

## Planned Composable `SignalStage<In, Out>` Families (Zero-Allocation Static Dispatch)
* **Receiver-Agnostic Front-End Conditioning:**
  * Generic **`PassbandEqualizer`** FIR parameterized by `sdr_core::PassbandCalibration` (supports flat passthrough, inverse-sinc compensation, or arbitrary measured passband slopes such as the optional `fi12xx_m1967d_salvaged` VSB profile).
  * **`IqImbalanceDcCorrector`** (`SignalStage`) for `ZeroIfQuadrature` front-ends (blind/calibrated gain & phase balance + DC-offset removal).
* **Channel Filtering, Arbitrary Resampling & Timing Recovery:** Half-Band & sharp IFIR/FRM channel filters; even-length Vesma–Saramäki Modified Farrow ($\tilde{\mu} = \mu - 0.5$) & Transposed Farrow ASRC (for arbitrary baseband-to-48 kHz audio matching and Gardner/Mueller–Muller symbol timing).
* **Demodulation Chains (`enum DemodChain`):** `Wfm`, `Nfm`, `AmEnvelope`, `SsbWeaver`, `CostasBpsk`, `RawIqPassthrough`.
* **Adaptive & Bayesian Tracking:** Regularized/Leaky NLMS, PBFDAF/MDF (with gradient zero-padding constraint), numerically positive-definite **QR-RLS** RFI cancellation, and **Joseph-form / SR-KF / SR-UKF** carrier/Doppler tracking (verified via NIS/NEES).
* **Time-Frequency, Wavelets & Voice Enhancement:** Frequency-Invariant (FI) NOLA WOLA STFT (`> 120 dB` `f32` / `> 290 dB` `f64` round-trip), shift-invariant **SWT / DT-CWT** impulsive RFI blanking, and **Ephraim–Malah MMSE-LSA + IMCRA / Min-Stats** weak-signal voice denoising.
* **Safety & Metrology:** Portable denormal guards + `NaN`/`Inf` sanitization in all feedback stages; planned clean-room reuse (permissive/`MPL-2.0`-compatible crates such as `rtcore-dsp`, `rtwin`, `TimeLessFFT`/`rtfft-rs`, `rtconv-simd`); verified against `>128-bit` quantized-input oracles with BMOA (`<B, M, O>`) attribution.
