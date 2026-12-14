# ADR-0005: Modern Complex DSP Architecture and Deterministic Physics vs. Statistical Inference Boundary

* **Status:** Accepted
* **Date:** 2026-12-14
* **Deciders:** SalatielBM22 (OpenStrata)

## Context

OpenStrata targets both modest embedded silicon (`iCESugar-Pro v1.3` `LFE5U-25F` + `ESP32-P4 Rev 1.3`) and high-capacity portable targets (`Muse Lab Colorlight i9+ v6.1` `XC7A50T` with 120 `DSP48E1` slices & 2× Gigabit RGMII + Linux SBCs like `Orange Pi RV2`, `Orange Pi 6 Plus`, and `Rockchip RK3588`). A naive SDR DSP stack (windowed FIRs, Lagrange interpolation, naive RLS/Kalman updates, spectral subtraction, and ad-hoc FFTs) fails under real RF impairments (VSB SAW slope, clock drift, impulsive RFI, coherent multipath, low-SNR Doppler, and finite-precision numerical breakdown).

## Decision

Adopt the four-pillar modern DSP research baseline specified in `docs/dsp/advanced-dsp-research.md` behind OpenStrata's Layer 2 `SignalStage<In, Out>` and FPGA AXI4-Stream contracts:

1. **FIR Synthesis & Phase Engineering:** Synthesize offline coefficients via Filip (2016) Improved Remez, Householder-QR WLS/IRLS/PCLS, Complex SOCP, or Convex Autocorrelation + strictly PD Olivier–Barnard/Orchard–Willson/Mian–Nainer/Pei–Lin spectral factorization (certified via Schur–Cohn and zero-FFT Kolmogorov Simpson 1/3 oracles). Deploy Vaidyanathan–Nguyen Half-Band, IFIR/FRM, Iterated FFA, and Sparse/FWL-MILP structures on FPGA targets as capacity permits.
2. **Bandlimited Arbitrary Resampling (ASRC):** Standardize continuous fractional delay and clock-drift compensation on even-length **Vesma–Saramäki Modified Farrow** (midpoint-centered $\tilde{\mu} = \mu - 0.5$) and **Transposed Farrow** (for arbitrary decimation), cascaded behind polyphase upsamplers when `< -140 dB` imaging is required.
3. **Numerically Positive-Definite Adaptive & Bayesian DSP:** Mandate **QR-RLS / Inverse-QR RLS** (never naive RLS $\mathbf{P}$ updates), **PBFDAF/MDF** with gradient constraint, **Joseph-form / SR-KF / SR-UKF** validated by **NIS/NEES**, and **MVDR/LCMV (with diagonal loading) + Root-MUSIC/TLS-ESPRIT + FBSS + Wax–Kailath MDL** for multi-antenna extensions.
4. **Time-Frequency, Wavelet & Enhancement Hygiene:** Lock **Frequency-Invariant (FI)** STFT phase convention, require NOLA WOLA (`> 120 dB` `f32` / `> 290 dB` `f64` round-trip), mandate shift-invariant **SWT/DT-CWT** for impulsive RFI blanking, and standardize voice denoising on **Ephraim–Malah MMSE-LSA + IMCRA/Min-Stats**.
5. **Strict Deterministic Physics vs. Statistical/Neural Boundary:** Confine Compressed Sensing (`MASS`/CoSaMP), GPR, and RFML classifiers (`STFT-CNN`, `WBSig53` detectors) strictly to optional Layer 4 Linux SBC/host consumers with explicit sparsity/OOD audits — never inside deterministic Layer 0–3 signal-processing or metrology paths.

## Consequences

* **Positive:** Every advanced algorithm plugs cleanly into the same `SignalStage` / AXI4-Stream boundaries without forcing hardware lock-in, scaling naturally from `LFE5U-25F + ESP32-P4` up to `XC7A50T + Gigabit VITA-49 + Orange Pi 6 Plus / FutureSDR`.
* **Negative:** Higher verification rigor (mandatory `>128-bit` quantized-input oracles, BMOA attribution, NIS/NEES checks, and realized FWL revalidation after every quantization).
* **Mitigation:** Automate oracle and contract checks offline in `sim/oracles/` (Python `mpmath` / Julia `BigFloat`) before promoting any kernel to embedded firmware or RTL.
