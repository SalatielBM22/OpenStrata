# Advanced & Modern DSP Research Roadmap for OpenStrata

> **Status:** `[WIP, Work In Progress]` — Scientific DSP Research Specification (Pre-Implementation)
>
> **Scope:** Bridges classical SDR signal chains with modern, research-grade FIR phase engineering, arbitrary resampling (Farrow/B-spline), adaptive interference cancellation & Bayesian/subspace estimation, and shift-invariant time-frequency/wavelet processing — explicitly partitioned across **Lattice `LFE5U-25F`**, **AMD/Xilinx `XC7A50T` (Muse Lab Colorlight i9+)**, **ESP32-P4 Rev 1.3**, and **Linux SBCs** (`Orange Pi RV2`, `Orange Pi 6 Plus`, `RK3588`).

---

## 1. Hardware-Aware Partitioning of Modern DSP Algorithms

Each advanced DSP family is assigned strictly according to Roofline regime, DSP slice budget, numerical conditioning, and real-time WCET/latency bounds:

| DSP Pillar | `iCESugar-Pro` (`LFE5U-25F`, 28 sysDSP) | `Colorlight i9+` (`XC7A50T`, 120 DSP48E1 + 2×1GbE) | `ESP32-P4 Rev 1.3` (360 MHz RV32 + PIE, Core 1 RT) | `Linux SBC` (`Orange Pi RV2/6`, `RK3588`, `FutureSDR`) |
| :--- | :--- | :--- | :--- | :--- |
| **1. FIR Synthesis & Phase** | Exact-width CIC + short symmetry-folded inverse-sinc FIR (FWL/MCM) | Multi-stage **Half-Band** + **FRM/IFIR** sharp channelizers + **Iterated FFA** | **VSB SAW (`M1967D`) Equalizer** (Linear or PD Minimum-Phase FIR) + channel FIR | Arbitrary high-order convex LP/SOCP/KYP-SDP filter synthesis & partitioned convolution |
| **2. Resampling & ASRC** | Fixed integer CIC decimation | **Modified / Transposed Farrow ASRC** + Polyphase bank (symbol timing & clock-drift recovery) | Rational polyphase audio SRC (`48 kHz`) + lightweight Farrow timing loop | **Hybrid Polyphase + Modified Farrow ASRC** (`< -140 dB` imaging), **Unser B-Spline / O-MOMS**, **FINUFFT / GPR / CS** offline analysis |
| **3. Adaptive & Estimation** | Raw I/Q + sticky clip/overflow counters | Fixed-point **QR-RLS** (Givens systolic) RFI notch / co-channel canceler | Regularized **Leaky NLMS**, **Joseph / SR-KF** carrier & LEO Doppler tracking (NOAA/APT) | **PBFDAF/MDF**, **SR-UKF**, **Particle/SMC**, **MVDR/LCMV/GSC** (multi-board coherent array), **Burg / Root-MUSIC / TLS-ESPRIT + FBSS + MDL** |
| **4. Time-Frequency & Separation** | Optional short window/FFT trigger | Pipelined **STFT** spectrogram engine + direct 1 GbE VITA-49.2 offload | **WOLA STFT/ISTFT** (FI-locked), **Ephraim–Malah MMSE-LSA + IMCRA** voice denoiser | **Invertible NSGT / sliCQT**, **1st/2nd-Order Synchrosqueezing (SST)**, **SWT / DT-CWT** impulse blanking, **IS-NMF / IVA / ILRMA**, optional **RFML** (`STFT-CNN` / `WBSig53`) |

---

## 2. Pillar 1 — Advanced FIR Synthesis, Phase Engineering & Hardware Co-Design

### 2.1 Orthogonal Synthesis Norm vs. Phase Policy
OpenStrata treats approximation norm and phase response as orthogonal engineering choices:
* **VSB SAW (`EPCOS M1967D`) Equalization:** The TV SAW filter has an asymmetric vestigial sideband slope across 41.25–45.75 MHz. Equalizing it to a flat SDR passband uses **Householder-QR WLS** (never normal equations $A^T A x = A^T b$, which square $\kappa(A)$), **IRLS/PCLS** (Burrus et al., 1994; Selesnick & Burrus, 1996), **Improved Parks–McClellan/Remez** (Filip, 2016 — barycentric Lagrange + Chebyshev colleague-matrix rootfinding + Clenshaw recovery), or **Convex Autocorrelation LP/SOCP/KYP-SDP** (Wu, Boyd & Vandenberghe, 1996/1998, enforcing exact $D = r_0 / 2$ in the KYP LMI and intersample safety margin $R(\omega_k) \ge \epsilon > 0$).
* **Low-Latency Minimum-Phase Channel & Equalization Filters:** Strictly separates the three minimum-phase problems:
  1. *Problem A (Magnitude $\to$ Intrinsic Minimum Phase):* Kolmogorov FFT / periodic Discrete Hilbert Transform (`DHilbT`) audited against a **structurally independent zero-FFT Kolmogorov composite Simpson 1/3 quadrature oracle**.
  2. *Problem B (Same-Length Root-Free Conversion):* **Mian–Nainer (1982)** off-unit-circle complex cepstrum with order-scaled radius search $\rho = \exp(\alpha / M)$ or **Pei–Lin (2006)** real cepstrum / purely real **Fast Hartley Transform (`FHT`/`DHCT`)** (Pei & Jaw, 1989) — avoiding companion-matrix root-finding (`np.roots`), which degrades above $N \approx 128$ (Chen & Parks, 1986), and never applying invalid DC normalization to BPF/notch/EQ filters.
  3. *Problem C (Direct Optimal Equiripple / Constrained Minimum-Phase):* **Herrmann–Schüssler (1970)** or Convex LP/SOCP power polynomial lifted strictly past semi-definiteness via **Olivier & Barnard (2022)** ($W = G + (\tau + \epsilon)I$ at the $E_{L_2}(\gamma)$ waterfall point) + banded Cholesky warm start + **Orchard–Willson (2003)** / **Wilson (1969) Newton–Raphson** refinement, certified root-free via extended-precision **Schur–Cohn** reflection coefficients ($|k_m| < 1 - \text{tol}$).
* **Acronym Disambiguation:** OpenStrata strictly separates **Discrete Hilbert Transform (`DHilbT`)** (phase reconstruction) from Bracewell's **Discrete Hartley Transform (`DHT`/`FHT`)** (purely real orthogonal transform).

### 2.2 Sharp Multirate, Sparse & Multiplierless FPGA Filtering
* **Half-Band (`M = 2`, $N = 4K - 1$):** Exact **Vaidyanathan & Nguyen (1987)** synthesis via an even-length Type-II prototype of length $2K = (N + 1)/2$ (~50% exact zero taps).
* **IFIR (Neuvo, Dong & Mitra, 1984) & FRM (Lim, 1986):** For narrow transition bands ($\Delta\omega / 2\pi < 0.005$) on `XC7A50T` or `LFE5U-25F`, Frequency-Response Masking $H(z) = F(z^L) G_a(z) + F_c(z^L) G_c(z)$ reduces multipliers by **4×–15×** while preserving exact linear phase.
* **Iterated Fast FIR Algorithms (FFA; Mou & Duhamel, 1991):** $L = 2^k$-parallel Karatsuba/CRT decomposition reduces multipliers per output sample by $(3/4)^k$ (ideal for wideband parallel FPGA pipelines).
* **FWL, Multiplierless MCM, DA-OBC & Sparse FIR:** Because direct coefficient rounding loses `6–20 dB` stopband attenuation and can push minimum-phase zeros outside $|z| = 1$, FPGA coefficients undergo **FWL MILP/Branch-and-Bound** (Kodek, 1980; Karpinski et al., 2024), graph-based **Multiple Constant Multiplication (`RAG-n`, `Hcub`, CSE)** (Dempster & Macleod, 1995; Voronenko & Püschel, 2007), **Offset-Binary-Coded Distributed Arithmetic (`DA-OBC`)** (White, 1989), or **Reweighted-$L_1$ Sparse LP** (Baran, Wei & Oppenheim, 2010). Every quantized/pruned filter is treated as a **new realization** and re-certified on a dense grid ($\ge 8N\text{–}16N$).

---

## 3. Pillar 2 — Signal Interpolation, Arbitrary Resampling (ASRC) & Reconstruction

### 3.1 Deterministic Bandlimited SOTA (Farrow, Transposed Farrow & Polyphase ASRC)
SDR demodulators require continuous fractional delay for **symbol timing recovery** (Gardner / Mueller–Müller loops) and **asynchronous sample-rate conversion (ASRC)** between the external 36/40 MHz ADC crystal oscillator and downstream 48 kHz audio DACs or arbitrary digital symbol rates:
* **Modified Farrow Structure (Farrow, 1988; Vesma & Saramäki, 2007):** For even subfilter length $N$, shift fractional delay to the half-sample midpoint $\tilde{\mu} = \mu - 0.5 \in [-0.5, 0.5]$ so subfilters $C_p(z)$ are strictly Type-II symmetric (even $p$) and Type-IV antisymmetric (odd $p$), halving multiplications via pre-adders and Horner evaluation. Synthesize subfilters in the frequency domain via **Minimax / Householder-QR WLS** across all spectral image bands — explicitly rejecting naive Lagrange/Hermite polynomials whose weak high-frequency image rejection (`-20` to `-40 dB`) corrupts wideband SDR spectra.
* **Transposed Farrow Structure (Vesma, Saramäki & Renfors, 2002):** Mandatory whenever performing arbitrary continuous **decimation** ($f_{\text{out}} < f_{\text{in}}$) so the anti-aliasing stopband scales automatically with the decimation ratio (see also wideband parallel-serial FPGA SRC in `arXiv:2312.14392v1` `[Preprint]`).
* **Two-Stage Hybrid Polyphase + Modified Farrow ASRC:** Cascade a fixed $2\times\text{–}8\times$ half-band/Remez polyphase upsampler (with explicit prototype **gain $L$**) into a short minimax Modified Farrow stage ($P = 3\text{–}5$, $N = 6\text{–}12$), achieving **passband ripple `< 0.001 dB`** and **image rejection `< -140 dB`** swept across 64–256 fractional phases $\tilde{\mu} \in [-0.5, 0.5]$.
* **Unser B-Splines & O-MOMS (Unser, 1999; Blu, Thévenaz & Unser, 2001):** Cubic ($z_1 = -2 + \sqrt{3}$) and quintic B-splines (or O-MOMS) paired with exact causal + anti-causal IIR prefiltering (`mirror` boundary initialization or truncated lookahead $K \approx 13$ samples for streaming) for smooth envelope/chirp interpolation on host/SBC targets.

### 3.2 Nonuniform, Sparse & Statistical Reconstruction (Strict Physics Boundary)
* **Nonuniform / Jittered Captures:** **FINUFFT** (Barnett et al., 2019) + Conjugate Gradient or **Gaussian Process Regression (GPR)** (Rasmussen & Williams, 2006; Wilson & Adams, 2013 Spectral Mixture kernels) solved strictly via **Cholesky factorization** of $(K + \sigma_n^2 I)$ (never explicit matrix inversion).
* **Sub-Nyquist Sparse Spectrum Sensing:** **Compressed Sensing ($L_1$ / BPDN / FISTA / ADMM / OMP)** (Candès, Romberg & Tao, 2006; Donoho, 2006; Beck & Teboulle, 2009) only after auditing signal compressibility in $\Psi$ and measurement incoherence/RIP.
* **Physics vs. Generative Boundary:** Neural/generative models (DDSP, FNO, SIREN, Diffusion/Flow Matching) carry statistical accuracy floors (`1e-2`–`1e-5`) and hallucination risk; they are strictly excluded from deterministic DDC, metrology, and calibrated RF measurement paths.

---

## 4. Pillar 3 — Adaptive Filtering, Interference Cancellation, Bayesian Tracking & Array Processing

### 4.1 Numerically Stable Adaptive Interference & Echo/Channel Cancellation
* **Leaky Regularized NLMS & APA:** Enforces explicit mean-square stability ($\mu \le 1 / (3\operatorname{tr}(\mathbf{R}))$ conservative bound for LMS, or regularized NLMS $0 < \mu < 2, \delta > 0$) for low-cost narrowband RFI notching on `ESP32-P4`.
* **QR-RLS / Inverse-QR RLS (Haykin, 2014; Sayed, 2008):** Naive matrix-inversion-lemma RLS ($\mathbf{P}[n]$) loses symmetry and positive-definiteness in `f32` and fixed-point FPGA pipelines. OpenStrata mandates **QR-RLS / Inverse-QR RLS** via orthogonal Givens rotations (halving condition number to $\sqrt{\kappa(\mathbf{R})}$ and guaranteeing $\mathbf{P} \succ 0$), ideally mapped onto the 120 `DSP48E1` slices of the **Muse Lab `XC7A50T`**.
* **PBFDAF / MDF & Frequency-Domain Kalman Filtering:** Partitioned block frequency-domain adaptive filtering (Soo & Pang, 1990 — enforcing the time-domain gradient zero-padding constraint against circular wrap-around) and **Frequency-Domain Kalman Filtering** (Enzner & Vary, 2006) for long multipath or wideband interference cancellation, alongside parallel kernel **APSM** (`arXiv:2207.05461v1` `[Preprint]`) as an exploratory SBC research option for nonlinear residual interference.

### 4.2 Bayesian State-Space Tracking (Doppler, Carrier Phase & Oscillator Drift)
For LEO satellite tracking (e.g., 137 MHz NOAA weather satellites) and low-SNR carrier/clock phase-frequency lock:
* **Joseph-Form KF & Square-Root KF (SR-KF):** Replace naive $(\mathbf{I} - \mathbf{K}\mathbf{H})\mathbf{P}$ updates with the symmetric PSD Joseph form or Cholesky/QR SR-KF.
* **Square-Root UKF (SR-UKF; Wan & van der Merwe, 2001):** Preferred over EKF for nonlinear frequency/phase/amplitude state models and avoids naive UKF's negative covariance weight ($W_0^{(c)} < 0$) non-PSD trap.
* **Particle / SMC Filters (Arulampalam et al., 2002):** For multi-modal fading/acquisition posteriors on SBCs, tracking **Effective Sample Size** ($\text{ESS} < N_p / 2$ systematic resampling).
* **Mandatory Consistency Diagnostics (Bar-Shalom et al., 2001):** Verify zero-mean white innovations via **NIS** (online) and **NEES** (Monte Carlo $\chi^2$ calibration).

### 4.3 Future Multi-Channel Coherent Array & High-Resolution Subspace Estimation
When scaling OpenStrata to multi-receiver coherent arrays (e.g., synchronized `Colorlight i9+` / `XC7A50T` boards over Gigabit Ethernet):
* **Adaptive Beamforming (Van Trees, 2002):** Enforce $d \le \lambda_{\min} / 2$ against grating lobes; strictly separate **MVDR** ($\mathbf{R}_{nn}$) from **MPDR** ($\mathbf{R}_{yy}$, vulnerable to target self-cancellation under steering mismatch); apply **Diagonal Loading** ($\hat{\mathbf{R}} + \gamma \mathbf{I}$) and monitor **White Noise Gain (WNG)**, plus **LCMV** / **GSC** constraints.
* **High-Resolution Spectral & DOA Estimation (Stoica & Moses, 2005):** **Burg AR** (guaranteed $|k_m| < 1$ minimum-phase stability on short snapshots), **Root-MUSIC** (Schmidt, 1986), and **TLS-ESPRIT** (Roy & Kailath, 1989) paired with **Forward–Backward Spatial Smoothing (FBSS)** for coherent multipath, **Wax–Kailath (1985) MDL** for strongly consistent model-order selection (never AIC alone), and **Cramér–Rao Lower Bound (CRLB)** benchmarking.

---

## 5. Pillar 4 — Time-Frequency Analysis, Wavelets, Denoising & Signal Separation

### 5.1 Invertible Frame Transforms & Phase-Convention Discipline
* **Strict FI vs. TI Phase Convention Lock:** Every STFT/ISTFT pipeline in `crates/sdr-dsp` MUST declare and enforce a single phase convention end-to-end (**Frequency-Invariant `FI`** frame-local vs. **Time-Invariant `TI`** global-time) before computing phase derivatives for reassignment, synchrosqueezing, or phase-gradient operations.
* **WOLA / NOLA Dual Frames & Machine-Precision Round-Trip Gate:** Enforce Balian–Low oversampling ($M/a \ge 2$, typically $4\times$ Hann/root-Hann) and Weighted Overlap-Add (`WOLA`) with canonical dual synthesis windows. Unmodified analysis–synthesis round-trip MUST reach **`> 120 dB` SNR in `f32`** and **`> 290 dB` in `f64`** before enabling any spectral mask or modifier.

### 5.2 High-Resolution Non-Stationary Analysis & Shift-Invariant Wavelets
* **Invertible NSGT / sliCQT (Holighaus et al., 2013):** Replaces non-invertible classical CQT whenever logarithmic-resolution analysis and perfect synthesis are required.
* **Reassignment & 1st/2nd-Order Synchrosqueezing Transform (SST; Auger & Flandrin, 1995; Daubechies, Lu & Wu, 2011; Oberlin et al., 2015):** Sharpens instantaneous-frequency ridges of fast FM chirps, radar pulses, and Doppler-shifted satellite signals beyond Heisenberg–Gabor blur while preserving linear mode invertibility under SST.
* **Shift-Invariant Wavelets (`SWT` / `DT-CWT` / Lifting):** For impulsive noise blanking (ignition/power-line/lightning spikes in VHF/UHF) and multi-scale RF transient detection, mandate **Stationary/Undecimated Wavelet Transform (`SWT` / Algorithm à Trous)** or **Dual-Tree Complex Wavelet Transform (`DT-CWT`; Selesnick, Baraniuk & Kingsbury, 2005)** — explicitly avoiding critically decimated DWT whose shift-variance destabilizes transient thresholding. Use the **Lifting Scheme** (Sweldens, 1996) for low-memory integer/fixed-point `CDF 9/7` or `dbN` paths.

### 5.3 Baseband Audio Denoising, Blind Separation & Edge RFML (Isolated Tier)
* **Weak-Signal Voice Denoising (AM / SSB / NFM):** Reject naive spectral subtraction (Boll, 1979) due to metallic musical noise; implement **Ephraim–Malah MMSE-LSA** (1985) with exact exponential-integral $E_1(\nu)$ gain, **Decision-Directed a priori SNR** ($\alpha_{\text{DD}} \approx 0.98$), and **Minimum Statistics** (Martin, 2001) or **IMCRA** (Cohen, 2003) noise-PSD estimation — evaluated on both stationary and non-stationary noise with **SI-SDR** (Le Roux et al., 2019) and **PESQ/STOI**.
* **Unsupervised Co-Channel Separation (SBC Tier):** **Itakura–Saito NMF** (scale-invariant, Févotte et al., 2009) and multi-channel **IVA / ILRMA** (Kim et al., 2007; Kitamura et al., 2016) resolving frequency-bin permutation ambiguity without labeled training data.
* **Optional Edge RFML Classification & Wideband Detection (Strictly Non-Metrological):** On `XC7A50T` or Linux SBCs (`Orange Pi 6 Plus` / `RK3588`), complex STFT spectrograms can feed lightweight quantized classifiers such as 16-bit fixed-point **STFT-CNN** Automatic Modulation Classification (Jung, Woo & Mukhopadhyay, *IEEE Access* 2023) or wideband spectrogram object detection benchmarked against **WidebandSig53 (`WBSig53` / `TorchSig`)** (Boegner et al., 2022 `[Preprint]`). These models remain strictly isolated as optional consumer applications behind Layer 4 and never gate deterministic RF/DSP verification.
