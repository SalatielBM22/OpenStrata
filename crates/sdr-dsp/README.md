# `crates/sdr-dsp/` — Layer 2 Composable Real-Time DSP Kernel `[WIP]`

* **Attributes:** `#![no_std]`, `#![forbid(unsafe_code)]`, strictly `no_alloc` on all processing paths.
* **Planned Responsibilities:**
  * `SignalStage` implementations with zero-allocation static-dispatch `DemodChain` (`Wfm`, `Nfm`, `AmEnvelope`, `SsbWeaver`, `RawIqPassthrough`).
  * VSB SAW equalizer FIR compensating the `EPCOS M1967D` Nyquist slope.
  * Portable denormal guards + `NaN`/`Inf` sanitization in all feedback stages (IIR, PLL/Costas, AGC).
  * Planned clean-room reuse (pending `MIT OR Apache-2.0` verification) of `rtcore-dsp`, `rtwin`, `TimeLessFFT`/`rtfft-rs`, and `rtconv-simd`.
  * Validated against `>128-bit` quantized-input oracles with BMOA (`<B, M, O>`) numerical attribution.
