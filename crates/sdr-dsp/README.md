# `crates/sdr-dsp/` — Layer 2 Composable Real-Time DSP Kernel `[WIP]`

* **Attributes:** `#![no_std]`, `#![forbid(unsafe_code)]`, strictly `no_alloc` on all processing paths.
* **Research Specification:** Governed by [`docs/dsp/advanced-dsp-research.md`](../../docs/dsp/advanced-dsp-research.md) and [`ADR-0005`](../../docs/adr/0005-modern-dsp-architecture-and-physics-vs-inference-boundary.md).

## Planned Composable `SignalStage<In, Out>` Families (Zero-Allocation Static Dispatch)
* **Equalization & Channel Filtering:** VSB SAW equalizer FIR (synthesized via Filip Remez / Householder-QR WLS / IRLS / strictly PD minimum-phase spectral factorization), Half-Band & sharp IFIR/FRM channel filters.
* **Arbitrary Resampling & Timing Recovery:** Even-length Vesma–Saramäki Modified Farrow ($\tilde{\mu} = \mu - 0.5$) & Transposed Farrow ASRC (for arbitrary baseband-to-48 kHz audio matching and Gardner/Mueller–Muller symbol timing).
* **Demodulation Chains (`enum DemodChain`):** `Wfm`, `Nfm`, `AmEnvelope`, `SsbWeaver`, `CostasBpsk`, `RawIqPassthrough`.
* **Adaptive & Bayesian Tracking:** Regularized/Leaky NLMS, PBFDAF/MDF (with gradient zero-padding constraint), numerically positive-definite **QR-RLS** RFI cancellation, and **Joseph-form / SR-KF / SR-UKF** carrier/Doppler tracking (verified via NIS/NEES).
* **Time-Frequency, Wavelets & Voice Enhancement:** Frequency-Invariant (FI) NOLA WOLA STFT (`> 120 dB` `f32` / `> 290 dB` `f64` round-trip), shift-invariant **SWT / DT-CWT** impulsive RFI blanking, and **Ephraim–Malah MMSE-LSA + IMCRA / Min-Stats** weak-signal voice denoising.
* **Safety & Metrology:** Portable denormal guards + `NaN`/`Inf` sanitization in all feedback stages; planned clean-room reuse (`MIT OR Apache-2.0` verified) of `rtcore-dsp`, `rtwin`, `TimeLessFFT`/`rtfft-rs`, and `rtconv-simd`; verified against `>128-bit` quantized-input oracles with BMOA (`<B, M, O>`) attribution.
