# Modern Complex DSP, Advanced Filtering, Resampling, Estimation & Time-Frequency Research Dossier

> **Status:** `[WIP, Work In Progress]` — Scientific DSP Research & Architectural Mapping (Pre-Implementation)

This document defines the modern, research-grade signal processing methods planned across OpenStrata's FPGA gateware (`LFE5U-25F`, `XC7A50T`, `GW5A-25`) and heterogeneous software DSP layer (`crates/sdr-dsp` on `ESP32-P4`, `STM32`, `Linux SBCs`, and future `SHARC` targets). Every algorithm is partitioned strictly by **mathematical regime** (deterministic physics vs. statistical/Bayesian estimation vs. non-deterministic RFML), **numerical stability invariant**, and **hardware placement envelope**.

---

## 1. Advanced FIR Synthesis, Phase Engineering & Hardware Co-Design

### 1.1 Orthogonal Separation of Synthesis Solver and Phase Class
OpenStrata decouples the approximation norm/solver from the phase policy:

* **Linear-Phase Equiripple (Types I–IV) for Channel Selectivity & CIC Compensation:**
  * Primary offline synthesizer: **Filip (2016) Improved Parks–McClellan / Remez** (barycentric Lagrange interpolation + Chebyshev colleague-matrix rootfinding + Clenshaw tap recovery) avoiding classical Remez numerical breakdown at high orders ($N > 200$).
  * Arbitrary magnitude weighting & peak-constrained least squares: **Householder-QR WLS** (never normal equations $A^T A x = A^T b$, which square $\kappa(A)$) and **IRLS / PCLS** (Burrus, Barreto & Selesnick, 1994).
* **Minimum-Phase & Low-Delay Filters (VSB SAW Equalization & Low-Latency Baseband):**
  * The salvaged `EPCOS M1967D` TV SAW filter introduces an asymmetric Vestigial Sideband (VSB) Nyquist slope across ~41.25–45.75 MHz. Equalizing this curve with a minimum-phase or low-delay almost-linear FIR cuts group delay roughly in half relative to a linear-phase FIR of identical selectivity while doubling magnitude degrees of freedom.
  * **Three Distinct Minimum-Phase Problems (Never Conflated):**
    1. *Magnitude $\to$ Intrinsic Minimum Phase:* Homomorphic real cepstrum, periodic **Discrete Hilbert Transform (`DHilbT`)**, and Kolmogorov FFT are algebraically identical on the same periodic log-spectrum; OpenStrata mandates zero-FFT **Kolmogorov composite Simpson 1/3 direct quadrature** as a structurally independent oracle.
    2. *Same-Length Mixed $\to$ Minimum-Phase Conversion:* Root-free **Mian–Nainer (1982)** off-circle complex cepstrum (with order-scaled contour radii $\rho = \exp(\alpha / M)$ rather than a fixed $\rho = 1.02$) or **Pei–Lin (2006)** real cepstrum, or purely real **Fast Hartley Transform (`FHT`/`DHT`, Bracewell; Pei & Jaw, 1989)** — explicitly disambiguating `DHT`/`FHT` from `DHilbT`. Never apply DC-gain normalization (invalid for BPF/HPF/notch/EQ).
    3. *Direct Optimal Equiripple / Constrained Minimum-Phase Synthesis:* Construct a $(2N - 1)$-tap power polynomial via **Herrmann–Schüssler (1970)** or **Convex Autocorrelation LP / SOCP / KYP-SDP** (Wu, Boyd & Vandenberghe, 1996/1998, enforcing Fejér–Riesz $R(\omega) \ge \epsilon > 0$ with intersample margin and exact half-spectrum $D = r[0]/2$ in the KYP LMI). Lift strictly past the **Olivier–Barnard (2022) waterfall point** ($\gamma = \tau + \epsilon > |\lambda_{\min}|$) so the banded Toeplitz matrix is strictly positive definite, warm-start via banded Cholesky, and polish to the `binary64` floor ($\sim 10^{-17}$) via **Orchard–Willson (2003)** or **Wilson–Vostrý** Newton–Raphson.
  * **Root-Free Minimum-Phase Certification:** Verify realized zero confinement ($|z_k| < 1$) without ill-conditioned dense companion-matrix rootfinding via extended-precision **Schur–Cohn** reflection coefficients ($|k_m| < 1 - \text{tol}$).

### 1.2 Multirate & FPGA Hardware Co-Design (`LFE5U-25F` vs. `XC7A50T`)
Every quantized tap vector (`Q1.15`, `Q1.23`, `CSD`) defines a **new filter realization** requiring full dense-grid revalidation ($\ge 8N\text{–}16N$ frequency points):

| Structure | Mathematical / Hardware Principle | Primary OpenStrata Use Case | Best FPGA Fit |
| :--- | :--- | :--- | :--- |
| **Hogenauer CIC + Low-Rate Inverse-Sinc FIR** | Multiplierless $W_{\text{cic}} = W_{\text{in}} + \lceil N\log_2(RM)\rceil$ + short low-rate equalizer | Primary wideband DDC stage ($36\text{–}40\text{ MSPS} \to 250\text{ kSPS–2 MSPS}$) | All targets (`LFE5U-25F`, `GW5A-25`, `XC7A50T`) |
| **Half-Band Cascade (Vaidyanathan–Nguyen, 1987)** | Exact length-$N = 4K - 1$ design via length-$(N+1)/2$ Type-II prototype (~50% zero taps) | Clean power-of-two baseband decimation (`2×/4×/8×`) with low passband droop | `LFE5U-25F` & `XC7A50T` |
| **IFIR (Neuvo, 1984) & FRM (Lim, 1986)** | Stretched model $F(z^L)$ + masking filters $G_a(z), G_c(z)$ (`4×–15×` fewer MACs) | Razor-sharp adjacent-channel selectivity (narrowband FM, CW, SSB) | `LFE5U-25F` (saves scarce DSPs) & `XC7A50T` |
| **Iterated FFA (Mou & Duhamel, 1991)** | $L = 2^k$-parallel Karatsuba/CRT filtering reducing MACs/sample by $(3/4)^k$ | High-throughput parallel IF filtering before decimation | `XC7A50T` (120 `DSP48E1`) |
| **Symmetry-Folded Transposed / Systolic FIR** | Pre-adder $x[n] \pm x[N-1-n]$ halves multipliers; critical path $= T_{\text{mult}} + T_{\text{add}}$ | Direct match to Artix-7 `DSP48E1` built-in **25-bit pre-adder** | `XC7A50T` (native pre-adder), `LFE5U-25F` |
| **FWL MILP, MCM (`Hcub`/`RAG-n`), DA-OBC, Sparse LP** | Integer FWL optimization, shift-add DAGs, $2^{K-1}$ LUTs, reweighted-$L_1$ zero pruning (Baran et al., 2010) | Multiplierless fixed filters when DSP slices are allocated to multi-channel DDCs | `LFE5U-25F` (28 sysDSP) / `GW5A-25` |

---

## 2. Deterministic Resampling (ASRC), Nonuniform Recovery & Compressed Sensing

### 2.1 Hybrid Polyphase + Minimax Modified Farrow ASRC (Deterministic Physics)
In a real hybrid SDR, the external 36/40 MHz ADC crystal oscillator, the ESP32-P4/host audio DAC clock (48 kHz), and remote VITA-49.2 consumers operate on **asynchronous clock domains** (typical 10–50 ppm drift), and digital modems (FSK/PSK/NOAA APT) require arbitrary fractional symbol timing:

* **Two-Stage Industrial SOTA ASRC (Vesma & Saramäki, 2007; Yli-Kaakinen & Saramäki, 2013):**
  1. *Stage 1:* Fixed polyphase FIR upsampler (`2×–8×`, prototype scaled by gain $L$) opens a wide spectral guard band.
  2. *Stage 2:* Short even-length **Modified Farrow** filter ($P = 3\text{–}5$, $N = 6\text{–}12$) centered strictly around the half-sample midpoint $\tilde{\mu} = \mu - 0.5 \in [-0.5, 0.5)$ so subfilters $C_p(z)$ are Type-II symmetric (even $p$) and Type-IV antisymmetric (odd $p$), evaluated via Horner's rule:
     $$H(z, \tilde{\mu}) = \sum_{p=0}^{P} \tilde{\mu}^p C_p(z)$$
     Frequency-domain minimax/WLS optimization outperforms classical Lagrange/Hermite by >80 dB in stopband image rejection, reaching **`< -140 dB`** imaging across all fractional phases $\tilde{\mu}$ verified against `>128-bit` oracles.
* **Arbitrary Decimation ($f_{\text{out}} < f_{\text{in}}$):** Standard direct Farrow aliases under decimation; OpenStrata mandates the **Transposed Farrow Structure** (Vesma, Saramäki & Renfors, 2002) whenever continuously decimating to arbitrary symbol/audio rates.
* **Smooth Continuous Envelope / Timing Interpolation:** Where $C^2$/$C^4$ derivative smoothness is needed (e.g., symbol timing or calibration curve lookup), **Unser (1999) B-Splines** ($n = 3, 5$) or **O-MOMS** (Blu, Thévenaz & Unser, 2001) may be used strictly with their exact causal + anti-causal IIR prefilter $(b^n)^{-1}(z)$ (with truncated lookahead decay $|z_1|^K < 10^{-7}$ in streaming mode).

### 2.2 Nonuniform Recovery (GPR / NUFFT) & Sub-Nyquist Compressed Spectrum Sensing
* **Strict Physics vs. Inference Boundary:** Statistical/sparse recovery methods are **never** deployed in place of deterministic bandlimited filters on the primary demodulation chain where machine-precision linearity and zero statistical bias are required. They are explicitly scoped to **spectrum sensing, packet-drop repair, and sparse wideband monitoring** on Linux SBCs / host workstations:
  * **Gaussian Process Regression (GPR; Rasmussen & Williams, 2006):** Models dropped VITA-49 UDP bursts or jittered sweeps using **Normalized Sinc**, **Matérn** ($\nu = 3/2, 5/2$), or **Spectral Mixture** kernels (Wilson & Adams, 2013), solved exclusively via **Cholesky factorization** (`dpotrf`/`dpotrs`, never explicit matrix inversion) with calibrated predictive variance.
  * **NUFFT (Barnett et al., 2019 — FINUFFT):** $O(M \log M)$ nonuniform spectral recovery whenever lower Beurling density satisfies $D^- > 2B$.
  * **Compressed Wideband Spectrum Sensing ($L_1$ / BPDN / CoSaMP / MASS / wLASSO):** For sparse VHF/UHF occupancy detection across wide swept or multi-branch sub-Nyquist captures (Donoho, 2006; Candès, Romberg & Tao, 2006; **Sun et al., 2012** *IEEE TSP* MASS with prime-numbered asynchronous branches + CoSaMP; **Hamdaoui, Khalfi & Guizani, 2018** *IEEE Commun. Mag.* block-structured weighted LASSO). Always audit sparsity decay in $\Psi$ before applying $L_1$ solvers (FISTA/ADMM/OMP).

---

## 3. Adaptive Interference Cancellation, Bayesian Carrier Tracking & Array/Subspace DSP

### 3.1 Numerically Robust Adaptive RFI Cancellation & Equalization
Salvaged tuners and mixed-signal FPGA/MCU boards face persistent local interference (switching-supply spurs, clock harmonics, co-channel noise, and multipath fading):

* **Regularized NLMS & PBFDAF (MDF; Soo & Pang, 1990):** Low-cost interference/notch cancellation and frequency-domain adaptive equalization on `ESP32-P4` / `STM32` (reusing `TimeLessFFT` / `rtconv-simd`), enforcing strict PBFDAF time-domain gradient zero-padding to prevent circular wrap-around aliasing and mean-square step-size stability bounds.
* **QR-RLS / Inverse-QR RLS (Givens Rotations; Haykin, 2014; Sayed, 2008):** Naive RLS matrix-inversion-lemma updates ($\mathbf{P}[n] = \lambda^{-1}(\mathbf{P}[n-1] - \mathbf{k}\mathbf{x}^H\mathbf{P}[n-1])$) lose symmetry and positive-definiteness in `f32` or fixed-point. OpenStrata mandates **QR-RLS / Inverse-QR RLS** whenever $\kappa(\mathbf{R}) > 10^4$ (implementable on `Linux SBC` or accelerated via CORDIC Givens rotations on **`XC7A50T`**'s 120 `DSP48E1` slices).

### 3.2 Bayesian State-Space Carrier, Doppler & Phase Tracking
Conventional fixed-bandwidth Costas loops and PLLs lose lock under low SNR, deep fading, or rapid Doppler ramps (e.g., LEO NOAA/weather satellites at 137 MHz and UAV telemetry):

* **Joseph-Form & Square-Root Kalman Carrier Tracking (Kalman, 1960; Bar-Shalom et al., 2001):** Track phase, frequency offset, and Doppler rate $[\theta_k, \omega_k, \dot{\omega}_k]^T$ using strictly symmetric PSD **Joseph-form** updates or **Square-Root KF (SR-KF)** Cholesky propagation (never naive $(\mathbf{I} - \mathbf{K}\mathbf{H})\mathbf{P}$).
* **Adaptive-Covariance Kalman Filter (AKF; Cheng et al., 2024, DOI `10.3390/electronics13071288`):** Monitors innovation orthogonality via an online **$\chi^2$ (NIS) consistency test**, dynamically scaling process noise covariance $\mathbf{Q}_k$ only during fades or high-dynamic maneuvers (~34–43% overhead vs. standard KF while maintaining carrier lock where PLLs and static KFs lose lock).
* **Nonlinear Extensions:** Where strong discriminator nonlinearity dominates, use **Square-Root UKF (SR-UKF; Wan & van der Merwe, 2001)** to avoid negative-weight $W_0^{(c)} < 0$ non-PSD breakdown, or SIR **Particle Filters** (Arulampalam et al., 2002) with **ESS** resampling ($\text{ESS} < N_p / 2$). Certify all Bayesian filters via online **NIS** and Monte Carlo **NEES**.

### 3.3 Future Phase-Coherent Multi-Channel Expansion (Array & Subspace Estimation)
Because **`Colorlight i9+ v6.1 (XC7A50T)`** offers 120 `DSP48E1` slices, high pin count, and dual Gigabit Ethernet, OpenStrata's architecture leaves clean contract room for future phase-coherent multi-tuner/multi-ADC arrays:

* **Adaptive Beamforming (Van Trees, 2002):** Enforce ULA spacing $d \le \lambda_{\min}/2$ to avoid grating lobes. Prefer **MVDR** (noise-only covariance $\mathbf{R}_{nn}$) over **MPDR** (which suffers target self-cancellation under steering mismatch) with mandatory **Diagonal Loading** ($\hat{\mathbf{R}} + \gamma \mathbf{I}$) and **White Noise Gain (WNG)** constraints, alongside **LCMV** (Frost, 1972) and **GSC** (Griffiths & Jim, 1982) for directional RFI nulling.
* **High-Resolution Spectral & DOA Estimation (Stoica & Moses, 2005):** **Burg AR** (guaranteed reflection stability $|k_m| < 1$), **Root-MUSIC** (Schmidt, 1986), and **TLS-ESPRIT** (Roy & Kailath, 1989), paired with **Forward–Backward Spatial Smoothing (FBSS)** for coherent multipath, **Wax–Kailath MDL** (1985) for consistent model-order selection (avoiding AIC over-estimation), and **CRLB** variance benchmarking.

---

## 4. Modern Time-Frequency Analysis, Wavelets, Audio Denoising & RFML Horizon

### 4.1 Invertible Time-Frequency Frames & Phase-Convention Discipline
* **Locked Phase Convention:** OpenStrata locks the **Frequency-Invariant / Frame-Local (`FI`)** STFT convention across waterfall, reassignment, and denoising modules (explicitly converting to/from **Time-Invariant (`TI`)** when implementing continuous-time phase-gradient formulas). Mixing FI and TI conventions silently breaks phase derivatives.
* **NOLA / Dual-Window WOLA:** Unmodified STFT $\to$ ISTFT round-trip must exceed **`> 120 dB` SNR in `f32`** and **`> 290 dB` in `f64`** (oversampling $M/a \ge 2$ per Balian–Low; Gröchenig, 2001; Griffin & Lim, 1984).
* **Logarithmic & Sharp Ridge Analysis:**
  * **Invertible NSGT / sliCQT (Holighaus et al., 2013):** Replaces non-invertible classical CQT with painless canonical dual frames for multi-decade spectral inspection and subband filtering.
  * **Reassignment (Auger & Flandrin, 1995) & 1st/2nd-Order Synchrosqueezing (SST; Daubechies, Lu & Wu, 2011; Oberlin et al., 2015):** Sharpens blurred FM/chirp/Doppler tracks while preserving exact linear mode reconstruction under SST (computed stably via derivative/ramped windows $X_{Dg}/X_g$, never finite-differencing wrapped phase).

### 4.2 Shift-Invariant Wavelets & Lifting for Impulsive QRN / Transient Blanking
* **Why Critically Decimated DWT Fails for RF Noise Blanking:** Standard decimated DWT is shift-variant (a 1-sample offset scrambles subband energy).
* **OpenStrata Wavelet Policy:** Use the **Stationary / Undecimated Wavelet Transform (`SWT` / Algorithm à Trous)** or **Dual-Tree Complex Wavelet Transform (`DT-CWT`; Selesnick, Baraniuk & Kingsbury, 2005)** for shift-invariant impulsive RFI blanking and weak-burst detection. Use the **Lifting Scheme (Sweldens, 1996)** (`CDF 5/3` / `CDF 9/7`) whenever integer-to-integer, in-place, zero-allocation transforms are needed on FPGA (`XC7A50T` / `LFE5U-25F`) or MCU (`ESP32-P4`).

### 4.3 Post-Demodulation Voice Denoising & Isolated Wideband RFML Research Horizon
* **Classical Real-Time Voice Enhancement (Layer 2 `sdr-dsp`, `no_alloc`):** For noisy AM/SSB/NFM voice channels, reject naive spectral subtraction (severe musical noise) in favor of **Ephraim–Malah MMSE-LSA (1985)** with **decision-directed a priori SNR** ($\alpha_{\text{DD}} \approx 0.98$) and **Minimum Statistics / IMCRA** noise-PSD tracking (Martin, 2001; Cohen, 2003), evaluated with both stationary and non-stationary interference and perceptual metrics (PESQ/STOI/SI-SDR).
* **Wideband RFML Detection & Automatic Modulation Classification (Strictly Optional Layer 4 SBC / Accelerator Research):**
  * **Hardware-Aware STFT-CNN AMC (Jung, Woo & Mukhopadhyay, 2023, *IEEE Access*, DOI `10.1109/ACCESS.2023.3344175`):** Demonstrates that moving AMC to normalized STFT spectrograms with **16-bit fixed-point** weights cuts memory by ~50× and power by ~19× relative to 32-bit time-domain CNNs — matching the fixed-point capacity of `XC7A50T` or quantized ARMv9/RISC-V SIMD.
  * **Wideband Spectrogram Detection Benchmarks (Boegner et al., 2022 `[Preprint]`, `arXiv:2211.10335` — WBSig53 / TorchSig):** Provides an open benchmark (53 modulation classes, impaired fading/IQ-imbalance/CFO channels) for evaluating real-time spectrogram signal detectors (`DETR` / lightweight `YOLO` backbones) on `Orange Pi 6 Plus (CIX Sky1)` / `RK3588` consuming OpenStrata's VITA-49.2 stream.
  * **Strict Architectural Fence:** Any ML classifier/detector runs strictly as a **sideband observer** on Layer 4 SBCs/hosts; it never sits in the deterministic signal-integrity path or replaces verified physical demodulators.

---

## 5. Target Placement Matrix Across OpenStrata Hardware

| Modern DSP Block | `iCESugar-Pro` (`LFE5U-25F`, 28 DSP) | `Colorlight i9+` (`XC7A50T`, 120 DSP) | `ESP32-P4 Rev 1.3` (360 MHz RV32) | `Linux SBC` (OPi RV2 / 6+ / RK3588) |
| :--- | :---: | :---: | :---: | :---: |
| CORDIC NCO + Hogenauer CIC + Comp FIR | **Primary (RTL)** | **Primary (RTL, multi-ch)** | — | — |
| Symmetry-Folded Sharp FIR / IFIR / FRM | Folded / MCM / DA-OBC | **Full-Rate `DSP48E1` Pre-Adder** | VSB EQ FIR (`rtconv-simd`) | Full / Multi-ch (`FutureSDR`) |
| Hybrid Polyphase + Modified Farrow ASRC | Compact 1-ch (optional) | **Hardware ASRC (RTL)** | **Audio/Symbol ASRC (`no_std`)** | Multi-ch ASRC |
| PBFDAF / Regularized NLMS RFI Canceller | — | Hardware or Host | **Single-ch `no_std`** | Multi-ch `FutureSDR` |
| QR-RLS (Givens) / Adaptive Kalman Carrier Track | — | **CORDIC QR-RLS capable** | **SR-KF / AKF (scalar/3-state)** | Full Matrix QR-RLS / SR-UKF |
| SWT / Lifting Impulsive QRN Blanker | Integer Lifting (optional) | Integer Lifting / SWT | **1D Lifting / Short SWT** | Full SWT / DT-CWT / SST / NSGT |
| Ephraim–Malah MMSE-LSA Voice Denoiser | — | — | **Real-Time Audio (`no_alloc`)** | Real-Time + Multi-band |
| MVDR / Root-MUSIC / TLS-ESPRIT / GPR / CS / RFML | — | Multi-ADC capture + GbE VITA-49 | — | **Full SBC / Workstation Engine** |

---

## 6. Verification & Metrology Rules for Advanced DSP Stages

Every algorithm implemented from this dossier must pass:
1. **Regime & Stability Proof:** BIBO poles ($|z_i| < 1$), Schur–Cohn ($|k_m| < 1 - \text{tol}$), covariance PSD ($\lambda_{\min}(\mathbf{P}) > 0$ via QR-RLS/Joseph/SR-KF), step-size mean-square bounds, and Beurling/sparsity audits.
2. **Dense-Grid Realization Verification:** Post-quantization passband ripple, stopband attenuation, worst-case Farrow fractional-phase sweep ($\tilde{\mu} \in [-0.5, 0.5]$, 64–256 phases), and unmodified STFT round-trip SNR (`> 120 dB` `f32` / `> 290 dB` `f64`).
3. **`>128-Bit` Quantized-Input Oracles & BMOA (`<B, M, O>`):** Validate `f64` synthesis/factorization and `f32`/`Q1.15`/`Q1.31` kernels over exact quantized inputs $x_q$, reporting measured residuals rounded per **ABNT NBR 5891:2014** with explicit SI/RF units.
