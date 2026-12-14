# `crates/sdr-dsp/` — Layer 2 Composable Real-Time DSP Kernel `[WIP]`

* **Attributes:** `#![no_std]`, `#![forbid(unsafe_code)]`, strictly `no_alloc` on all processing paths.
* **Architectural Blueprint:** Governed by [`docs/architecture/advanced-dsp-and-filtering-research.md`](../../docs/architecture/advanced-dsp-and-filtering-research.md).
* **Planned Responsibilities:**
  * `SignalStage<In, Out>` implementations with zero-allocation static-dispatch `DemodChain` (`Wfm`, `Nfm`, `AmEnvelope`, `SsbWeaver`, `RawIqPassthrough`).
  * **Advanced FIR & Phase Stages:** Minimum-phase / low-delay VSB SAW equalizer FIR (compensating the `EPCOS M1967D` Nyquist slope), half-band / polyphase / IFIR channel filters.
  * **Deterministic ASRC Stages:** Hybrid Polyphase + Modified/Transposed Farrow fractional-delay resamplers (`< -140 dB` imaging) for clock-drift PPM tracking and arbitrary symbol timing.
  * **Adaptive & Bayesian Stages:** Regularized NLMS / PBFDAF RFI cancellation, QR-RLS (Givens), and Joseph/SR-KF + Adaptive-Covariance Kalman (`AKF`) carrier/Doppler tracking.
  * **Time-Frequency & Voice Denoising Stages:** Locked-FI NOLA STFT/ISTFT waterfall, shift-invariant SWT / integer Lifting impulsive QRN blanker, and Ephraim–Malah MMSE-LSA + IMCRA voice denoiser.
  * Portable denormal guards + `NaN`/`Inf` sanitization in all feedback stages.
  * Planned clean-room reuse (pending `MIT OR Apache-2.0` verification) of `rtcore-dsp`, `rtwin`, `TimeLessFFT`/`rtfft-rs`, and `rtconv-simd`.
  * Validated against `>128-bit` quantized-input oracles with BMOA (`<B, M, O>`) numerical attribution.
