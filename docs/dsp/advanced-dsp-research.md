# Modern & Complex DSP Research Dossier for OpenStrata

> **Status:** `[WIP, Work In Progress]` — Scientific DSP Research Specification (Pre-Implementation)
>
> **Scope:** Synthesizes state-of-the-art digital signal processing methods across **FIR synthesis & phase engineering**, **bandlimited & nonuniform resampling/ASRC**, **adaptive filtering, Bayesian tracking & array/DOA processing**, and **time-frequency, wavelet & enhancement transforms** mapped directly onto OpenStrata's FPGA (`LFE5U-25F`, `XC7A50T`) and host (`ESP32-P4`, `STM32`, Linux SBC) compute tiers.

---

## 1. Modern FIR Synthesis, Phase Engineering & Hardware Co-Design

### 1.1 Solving the `EPCOS M1967D` VSB SAW & CIC Droop Equalization Problem
The reference TV can tuner's `EPCOS M1967D` SAW filter introduces an asymmetric Nyquist VSB slope across ~41.25–45.75 MHz, while the FPGA Hogenauer CIC decimator introduces $\text{sinc}^{N_{\text{cic}}}$ passband droop. Classical windowed FIRs waste taps and latency; OpenStrata adopts four orthogonal modern synthesis methods (kept strictly decoupled from the chosen phase class):

1. **Improved Parks–McClellan / Remez Exchange (Filip, *ACM TOMS* 2016):**
   * Replaces legacy grid-search Remez (which fails above $N \approx 100\text{–}200$ or extreme stopband ratios) with **barycentric Lagrange interpolation**, **Chebyshev colleague-matrix continuous rootfinding**, and **Clenshaw tap recovery** (`BigFloat`/MPFR whenever $\delta_s < 10^{-8}$).
   * Applied to linear-phase Types I–IV (factoring $Q(\omega)$ and enforcing structural zeros) for CIC inverse-sinc compensation $D_{\text{comp}}(\omega_{\text{low}}) = \big(\frac{R M \sin(\omega_{\text{low}}/(2R))}{\sin(M\omega_{\text{low}}/2)}\big)^{N_{\text{cic}}}$ and adjacent-channel roofing filters.
2. **Householder-QR WLS & IRLS / PCLS (Burrus, Barreto & Selesnick, 1994; Adams, 1991; Selesnick, Lang & Burrus, 1996):**
   * Solves arbitrary continuous magnitude/EQ masks (e.g., measured VSB SAW response) directly via **Householder QR** or SVD — never via normal equations $A^T A x = A^T b$, which square the condition number $\kappa(A)$.
   * Iteratively Reweighted Least Squares (IRLS) and Peak-Constrained Least Squares (PCLS) enforce hard maximum gain ceilings $|H(\omega)| \le G_{\max}$ so deep SAW skirt nulls are never over-boosted into noise amplification.
3. **Complex Chebyshev & Low-Delay SOCP (Karam & McClellan, 1995; Wu, Gao & Teo, 2013):**
   * Directly optimizes non-symmetric $N$-tap FIRs for prescribed passband group delay $d < (N - 1)/2$ and complex phase targets via globally convex Second-Order Cone Programming (SOCP), eliminating unnecessary linear-phase latency in real-time voice/CW/telemetry demodulation.
4. **Convex Autocorrelation Synthesis & Strictly Positive-Definite Minimum-Phase Spectral Factorization:**
   * Reformulates nonconvex magnitude-squared bounds $L(\omega)^2 \le |H(\omega)|^2 \le U(\omega)^2$ into autocorrelation variables $r[t]$ via Fejér–Riesz ($R(\omega) \ge \epsilon > 0$ on dense LP grid, or exact semi-infinite **KYP-SDP** with $D = r[0]/2$; Wu, Boyd & Vandenberghe, 1998).
   * **Three Distinct Minimum-Phase Problems (Never Conflated):**
     * *Problem A (Magnitude $\to$ Intrinsic Min-Phase):* Kolmogorov FFT / periodic Discrete Hilbert Transform (`DHilbT`) audited independently against **zero-FFT Kolmogorov composite Simpson 1/3 direct quadrature**.
     * *Problem B (Same-Length Conversion $N \to N$):* Root-free **Mian–Nainer (1982)** off-circle complex cepstrum (order-scaled contour radius $\rho = e^{\alpha/M}$), **Pei–Lin (2006)** real cepstrum, or purely real **Fast Hartley Transform (`FHT`/`DHCT`)** Hilbert computation (Pei & Jaw, 1989 — strictly disambiguating `DHilbT` vs. Bracewell's `DHT`/`FHT`), with zero DC-gain normalization.
     * *Problem C (Direct Optimal Equiripple / Convex Min-Phase):* **Herrmann–Schüssler (1970)** or convex $R(\omega)$ lifted **strictly past the waterfall point** $W = G + (\tau + \epsilon)I$ (**Olivier & Barnard, 2022** banded Cholesky warm start) and polished via **Orchard–Willson (2003)** Levenberg–Marquardt or **Wilson–Vostrý (1969/1975)** Newton–Raphson to the `binary64` floor ($\sim 10^{-17}$), certified root-free via extended-precision **Schur–Cohn** reflection coefficients ($|k_m| < 1 - \text{tol}$).

### 1.2 Multirate, Sharp-Transition & Hardware-Co-Designed FIRs (ECP5-25F vs. XC7A50T)
Because `LFE5U-25F` has 28 `sysDSP` slices and `XC7A50T` has 120 `DSP48E1` slices, hardware FIRs follow strict multiplier-economy and quantization rules:

| Architecture | Mathematical Mechanism | Multiplier Saving / Benefit | Primary OpenStrata Target |
| :--- | :--- | :--- | :--- |
| **Vaidyanathan–Nguyen Half-Band** (1987) | Length $N = 4K - 1$ synthesized from exact length-$2K$ Type-II prototype $g[n]$ | ~50% exact zero taps; ideal for $2^P$ decimation cascades | `LFE5U-25F` & `XC7A50T` post-CIC stages |
| **IFIR** (Neuvo et al., 1984) & **FRM** (Lim, 1986) | $H(z) = F(z^L)G_a(z) + (z^{-D_F} - F(z^L))G_c(z)$ | `4×–15×` fewer multipliers on ultra-sharp adjacent-channel masks | `XC7A50T` narrowband channelizers |
| **Iterated FFA** (Mou & Duhamel, 1991; Parker & Parhi, 1997) | Nested 2-parallel Karatsuba/CRT decomposition ($L = 2^k$ parallel outputs) | $(3/4)^k N$ mults/sample (`-25%` @ $L=2$, `-43.75%` @ $L=4$) | `XC7A50T` wideband parallel paths |
| **Cascaded Complementary Channelizer** (Hao et al., 2023) | Multi-stage complementary subfilters + multiplexer stitching | ~8× fewer mults vs. DFTFB; dynamic non-uniform bandwidths | `XC7A50T` multi-channel SDR upgrade |
| **Sparse Reweighted-$L_1$ FIR** (Baran, Wei & Oppenheim, 2010) | Iterative LP $w_n^{(k+1)} = 1/(|h_n^{(k)}| + \epsilon)$ | `20%–50%` zero taps beyond Half-Band zeros | DSP-constrained `LFE5U-25F` / `GW5A-25` |
| **FWL MILP + MCM (`RAG-n`/`Hcub`) / DA-OBC** | Exact integer-tap optimization (Kodek 1980; Karpinski 2024) + shift-add DAGs (Voronenko & Püschel 2007) / OBC LUTs (White 1989) | Eliminates direct quantization stopband loss (`6–20 dB`) and eliminates DSP slices where needed | Multiplierless FPGA stages |

*Mandatory Invariant:* Every quantization (`f64` $\to$ `f32` / `Q1.23` / `Q1.15` / CSD) or sparse pruning creates a **new realization** that must be re-verified directly from realized $h[n]$ on a dense grid ($\ge 8N\text{–}16N$).

---

## 2. Modern Signal Interpolation, Arbitrary Resampling (ASRC) & Sub-Nyquist Recovery

### 2.1 Deterministic Arbitrary Sample-Rate Conversion & Symbol Timing Recovery
In a real hybrid SDR, the ADC oscillator (e.g., 36 MHz or 40 MHz), the audio output clock (48.000 kHz), and remote transmitter symbol clocks are **asynchronous** and drift by tens of ppm. OpenStrata employs frequency-domain-optimized polynomial structures rather than classical Lagrange/Hermite interpolators (which suffer `-20` to `-40 dB` high-frequency aliasing):

1. **Even-Length Modified Farrow Structure (Farrow, 1988; Vesma & Saramäki, 2007):**
   * Centers fractional delay around the half-sample midpoint $D_{\text{mid}} = (N - 1)/2$ using $\tilde{\mu} = \mu - 0.5 \in [-0.5, 0.5)$:
     $$H(z, \tilde{\mu}) = \sum_{p=0}^{P} \tilde{\mu}^p C_p(z)$$
   * Every subfilter $C_p(z)$ is strictly **Type-II symmetric** (even $p$) or **Type-IV antisymmetric** (odd $p$), halving multipliers via pre-adders and Horner evaluation.
   * Directly drives **Gardner / Mueller–Muller symbol timing recovery** and continuous **clock-drift ASRC** without VCO crystal pulling.
2. **Transposed Farrow Structure (Vesma, Saramäki & Renfors, 2002):**
   * Standard Farrow aliases when decimating ($f_{\text{out}} < f_{\text{in}}$). For arbitrary fractional decimation (e.g., arbitrary baseband-to-48 kHz audio conversion), OpenStrata specifies the **transposed Farrow structure**, whose anti-aliasing stopband scales automatically with the decimation ratio.
3. **Hybrid Polyphase + Modified Farrow ASRC (Target `< -140 dB` Imaging):**
   * Cascades a fixed 2×–8× Remez/Half-Band polyphase upsampler (with explicit passband **gain $L$** compensating $1/L$ zero-stuffing loss) ahead of a short minimax Modified Farrow ($P = 3\text{–}5, N = 6\text{–}12$), achieving `< 0.001 dB` ripple and `< -140 dB` image rejection verified across 64–256 dense $\tilde{\mu}$ phases against a `>128-bit` oracle.
4. **Unser B-Splines (1999) & O-MOMS (Blu, Thévenaz & Unser, 2001):**
   * For offline/buffered resampling or smooth envelope interpolation, applies exact causal + anti-causal all-pole IIR prefiltering ($z_1 = -2 + \sqrt{3}$ for cubic B-spline; $z_1 \approx -0.34413$ for cubic O-MOMS) with mirror boundary initialization (or truncated lookahead $|z_1|^K < 10^{-7}$ for streaming).

### 2.2 Nonuniform Recovery, Gaussian Processes & Sub-Nyquist Spectrum Sensing
Strictly separated from deterministic bandlimited physics (Gate 1 boundary):

* **Nonuniform Sampling & NUFFT (Marvasti et al., 1991; Barnett et al., 2019 — FINUFFT):** Recovers jittered or irregularly timestamped captures in $O(M \log M)$ whenever lower Beurling density satisfies $D^- > 2B$.
* **Gaussian Process Regression (GPR; Rasmussen & Williams, 2006; Wilson & Adams, 2013):** Recovers missing-packet / irregular telemetry bursts with calibrated uncertainty $\mathbb{V}[f(t_*)] = k(t_*, t_*) - \|v\|_2^2$ using **Cholesky-only factorization** (`dpotrf`/`dpotrs`, never explicit matrix inversion) with Normalized Sinc, Matérn ($3/2, 5/2$), or Spectral Mixture kernels.
* **Compressed Sensing & Sub-Nyquist Wideband Sensing (Donoho, 2006; Candès et al., 2006; Sun et al., *IEEE TSP* 2012):** For sparse wideband spectrum occupancy monitoring (where most channels are idle), **Multi-rate Asynchronous Sub-Nyquist Sampling (MASS)** using prime-numbered sample lengths across parallel sub-Nyquist branches + **CoSaMP / FISTA / ADMM** ($L_1$/BPDN) achieves low mutual coherence ($\mu = 1/v$) without nanosecond inter-branch synchronization. *Mandatory guardrail:* Always audit spectral sparsity in $\Psi$ before enabling CS; never apply CS to dense broadband noise-like channels.

---

## 3. Adaptive Filtering, RFI Cancellation, Bayesian Tracking & Array/DOA Processing

### 3.1 Numerically Stable Adaptive Interference Cancellation & Equalization
Real-world urban RF reception (e.g., switching power supplies, local Ethernet/Wi-Fi harmonics, multipath fading) benefits from swappable adaptive `SignalStage` blocks:

* **Regularized & Leaky NLMS / APA (Haykin, 2014; Sayed, 2008):** Enforces mean-square stability ($0 < \mu < 2$, $\delta > 0$) and weight-leakage regularization for low-cost narrowband RFI notch filters and blind channel equalization on `ESP32-P4`.
* **Partitioned Block Frequency-Domain Adaptive Filter (PBFDAF / MDF; Soo & Pang, 1990):** Handles long multipath/echo-like interference paths via 50%-overlap FFTs (`TimeLessFFT`/`rtfft-rs`) with the **mandatory time-domain gradient zero-padding constraint** preventing circular wrap-around aliasing.
* **QR-RLS & Inverse-QR RLS (Mandatory Over Naive RLS):** Naive RLS covariance updates $\mathbf{P}[n] = \lambda^{-1}(\mathbf{P}[n-1] - \mathbf{k}\mathbf{x}^H \mathbf{P}[n-1])$ lose symmetry and positive-definiteness in `f32` and fixed-point FPGA hardware. OpenStrata mandates **QR-RLS / Inverse-QR RLS** via orthogonal Givens rotations, preserving $\mathbf{P} \succ 0$ and reducing condition number from $\kappa(\mathbf{R})$ to $\sqrt{\kappa(\mathbf{R})}$ (directly implementable in CORDIC-based systolic arrays on `XC7A50T`).

### 3.2 Bayesian Carrier, Phase & LEO Satellite Doppler Tracking
For weak-signal VHF/UHF reception (e.g., 137 MHz NOAA weather satellites, 433 MHz CubeSat/UAV telemetry, high-Doppler aeronautical links):

* **Joseph-Form & Square-Root Kalman Filter (SR-KF; Kalman, 1960):** Tracks joint carrier phase, frequency offset, and Doppler rate $[\phi_k, \omega_k, \dot{\omega}_k]^T$ with guaranteed positive-definiteness (avoiding naive $(\mathbf{I} - \mathbf{K}\mathbf{H})\mathbf{P}$ covariance loss).
* **Square-Root Unscented Kalman Filter (SR-UKF; Wan & van der Merwe, 2001; Julier & Uhlmann, 2004):** Handles nonlinear I/Q discriminator observations without EKF Jacobian divergence or naive UKF negative-weight $W_0^{(c)} < 0$ PSD failure.
* **Mandatory Consistency Diagnostics (Bar-Shalom et al., 2001):** Validate filter tuning online via **NIS** ($\epsilon_{\nu,k} \sim \chi^2_m$) and in simulation via **NEES** ($\epsilon_{x,k} \sim \chi^2_n$). Reserve Particle Filters (SIR/SMC; Arulampalam et al., 2002) with **ESS** resampling ($< N_p / 2$) strictly for non-Gaussian multi-modal acquisition on SBC hosts.

### 3.3 Multi-Channel Array Beamforming & High-Resolution DOA (Future Dual-Channel / `XC7A50T` Extension)
Leveraging `XC7A50T`'s 120 `DSP48E1` slices and dual Gigabit PHYs (or a 2-channel switched array):

* **Spatial Aliasing & Robust Beamforming (Van Trees, 2002; Capon, 1969; Frost, 1972; Griffiths & Jim, 1982):** Enforce $d \le \lambda_{\min}/2$; strictly distinguish **MVDR** (noise-only covariance $\mathbf{R}_{nn}$) from **MPDR** (total covariance $\mathbf{R}_{yy}$, vulnerable to target self-cancellation under steering mismatch); enforce **Diagonal Loading** ($\hat{\mathbf{R}} + \gamma\mathbf{I}$) and **White Noise Gain (WNG)** bounds in MVDR, LCMV, and Generalized Sidelobe Canceller (GSC) spatial RFI nullers.
* **High-Resolution Subspace Spectral & DOA Estimation (Stoica & Moses, 2005):**
  * **AR/Burg** (guaranteed $|k_m| < 1$ minimum-phase stability on short captures), **Root-MUSIC** (Schmidt, 1986), and **TLS-ESPRIT** (Roy & Kailath, 1989).
  * Coherent multipath handled via **Forward–Backward Spatial Smoothing (FBSS)**; signal subspace dimension $p$ selected via strongly consistent **Wax–Kailath MDL (1985)** (never AIC, which asymptotically overfits); empirical RMSE benchmarked against the **Cramér–Rao Lower Bound (CRLB)**.
* **Low-Cost Practical SDR Direction Finding (Werner, Gardill & Hutter, 2025 `arXiv:2502.08592`):** Demonstrates **pseudo-coherent switched Uniform Circular Array (UCA)** DF using just **2 SDR channels** (1 central phase-reference antenna + 1 RF-switched 8-element UCA $\to$ virtual ULA + spatial-smoothing MUSIC), directly achievable on a dual-ADC `XC7A50T` OpenStrata expansion without an 8-channel coherent receiver.

---

## 4. Time-Frequency Analysis, Wavelets, Voice Denoising & Optional RFML

### 4.1 Frame-Invertible STFT, NSGT & Synchrosqueezing for Non-Stationary RF
* **Locked STFT Phase Convention & Tight Gabor Frames (Griffin & Lim, 1984; Gröchenig, 2001):** OpenStrata locks **Frequency-Invariant (FI / frame-local)** phase convention end-to-end across `sdr-dsp`, enforces NOLA Weighted Overlap-Add (WOLA) with $M / a \ge 2$ oversampling (per Balian–Low), and gates every STFT/ISTFT implementation on **`> 120 dB` (`f32`) / `> 290 dB` (`f64`)** unmodified round-trip SNR.
* **Invertible NSGT / `sliCQT` (Holighaus et al., 2013):** Replaces non-invertible naive CQT with painless Non-Stationary Gabor Frames when multi-octave logarithmic resolution is needed.
* **Reassignment & 1st/2nd-Order Synchrosqueezing (Auger & Flandrin, 1995; Daubechies, Lu & Wu, 2011; Oberlin, Meignen & Perrier, 2015):** Sharpens blurred chirp, radar, LoRa/CSS, and fast-Doppler ridges beyond the Heisenberg–Gabor limit while preserving linear mode reconstruction in SST (computed stably via derivative-window ratios $X_{Dg}/X_g$, never finite-differenced wrapped phase).
* **Shift-Invariant Wavelets for Impulsive RFI Blanking (Mallat, 2009; Sweldens, 1996; Selesnick, Baraniuk & Kingsbury, 2005):** Uses **Stationary/Undecimated Wavelet Transform (`SWT` / à trous)** or **Dual-Tree Complex Wavelets (`DT-CWT`)** and **Lifting Scheme** integer/in-place ladders — explicitly avoiding critically decimated DWT whose shift-variance corrupts transient noise blanking.

### 4.2 Classical Voice Enhancement for Analog/Weak-Signal Demodulators (SSB / AM / NFM)
To clean weak-signal voice audio after SSB/AM/NFM demodulation without introducing metallic "musical noise":
* Reject naive spectral subtraction (Boll, 1979) in favor of **Ephraim–Malah MMSE-LSA (1985)** (closed-form $E_1(\nu)$ gain driven by **Decision-Directed a priori SNR**, $\alpha_{\text{DD}} \approx 0.98$) coupled to **Minimum Statistics** (Martin, 2001) or **IMCRA** (Cohen, 2003) noise-PSD tracking — implemented as an allocation-free, low-latency Layer 2 `SignalStage` evaluated via zero-mean **SI-SDR**, **PESQ**, and **STOI/ESTOI** on both stationary and non-stationary noise.

### 4.3 Optional SBC/Host Wideband RFML (Strictly Outside Deterministic Core)
On high-compute Linux SBC targets (`Orange Pi 6 Plus` CIX Sky1, `Rockchip RK3588`, or desktop `FutureSDR`), optional post-processing consumers may subscribe to VITA-49.2 streams for:
* **Hardware-Aware STFT-CNN Automatic Modulation Classification (Jung, Woo & Mukhopadhyay, *IEEE Access* 2023):** Uses STFT magnitude spectrograms + LayerNorm + 16-bit quantized CNNs (demonstrating 19× power and 50× memory reduction vs. raw 32-bit time-domain CNNs).
* **Wideband Spectrogram Signal Detection (Boegner et al., 2022 `arXiv:2211.10335` — `WBSig53` / `TorchSig`):** Detects and localizes multiple concurrent RF emissions directly in complex I/Q spectrograms.
* **Non-Negotiable Separation Invariant:** Neural/generative models carry statistical bias and finite error floors ($10^{-2}\text{–}10^{-5}$); they are **strictly forbidden** inside Layer 0–3 deterministic DSP or metrological calibration loops.
