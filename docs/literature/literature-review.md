# Literature Review: Portable Multi-Vendor FPGA + Heterogeneous Host Hybrid SDR Architecture

* **Generated:** 2026-12-13 (Updated: 2026-12-14 — expanded with Artix-7 `XC7A50T` & Modern Complex DSP Pillars)
* **Review Type:** Scoping Review (with reproducible search protocol and confidence grading)
* **Search Window:** Foundational classics (1960–2018) + Recent state of the art (2019–2026)
* **Databases & Sources Queried:** arXiv, IEEE Xplore / DOI metadata, ACM Digital Library, Lacuna Research Search (OpenAlex / IEICE / IEEE Access / IEEE TSP / Springer / arXiv), Brazilian national repositories (Portal de Periódicos da CAPES, BDTD/IBICT, Biblioteca Digital da SBrT, Repositório Institucional UFSC, UnB, UNICAMP), GitHub hardware repositories (`wuxx/icesugar-pro`, `wuxx/Colorlight-FPGA-Projects`, `litex-hub/litex-boards`), Context7 (`embedded-hal`, `linux-embedded-hal`, `FutureSDR`, `PeakRDL`), and Official Vendor/Standard Bodies.

---

## 1. Research Question

**Technical Scoping Framing (System / Method / Baseline / Evaluation Metric):**

* **System / Domain:** Hybrid superheterodyne Software-Defined Radio (SDR) combining an analog IF front-end (~41.25–45.75 MHz SAW passband), multi-vendor FPGA digital down-converters (`LFE5U-25F`, `XC7A50T`, `GW5A-25`), and heterogeneous software hosts (MCU RTOS + Linux SBCs).
* **Method / Intervention:** Bandpass undersampling + vendor-neutral SystemVerilog AXI4-Stream DDC (CORDIC NCO + exact-width Hogenauer CIC + Filip/convex/IFIR/FRM/Farrow compensation & resampling + Gray CDC FIFO + SystemRDL 2.0 CSRs) coupled to a 5-layer Ports & Adapters `no_std` Rust DSP kernel (`SignalStage`, QR-RLS/SR-KF/SR-UKF, SST/SWT, MMSE-LSA, VITA-49.2, optional `FutureSDR` flowgraph bridge).
* **Comparison Baseline:** Monolithic vendor-locked FPGA SDRs, 1-bit LVDS IF comparators, classical windowed FIRs / Lagrange interpolators / naive RLS & spectral subtraction, and SDK-coupled firmware.
* **Evaluation Metrics:** Alias-free dynamic range (SFDR/SNR under clock jitter), image rejection (`< -140 dB` hybrid ASRC), fixed-point `0 LSB` parity against `>128-bit` oracles, NIS/NEES Bayesian consistency, CRLB distance, FPGA LUT/DSP/BRAM utilization & $F_{\max}$, and cross-vendor portability effort.

---

## 2. Search Strategy

Search strings were formulated in English (international databases & Lacuna Research Search) and Portuguese (Brazilian CAPES/BDTD/SBrT/university repositories) covering eight intersecting pillars:
1. Bandpass undersampling & IF digitization for SDR.
2. Hardware-efficient FPGA DDC & modern FIR synthesis (CORDIC NCO, CIC, Filip Remez, strictly PD spectral factorization, IFIR/FRM/FFA, FWL MILP/MCM).
3. Bandlimited arbitrary resampling (Vesma–Saramäki Modified & Transposed Farrow, Unser B-splines, hybrid ASRC) and sub-Nyquist / nonuniform recovery (NUFFT, GPR, Compressed Sensing MASS).
4. Adaptive RFI cancellation (NLMS/APA/PBFDAF/QR-RLS), Bayesian tracking (Joseph/SR-KF, SR-UKF, SMC), and array/DOA processing (MVDR/LCMV/GSC, Root-MUSIC, TLS-ESPRIT, MDL, switched-UCA SDR DF).
5. Time-frequency frames (FI/TI STFT, NSGT/sliCQT, Reassignment/SST), shift-invariant wavelets (SWT/DT-CWT/Lifting), classical voice enhancement (MMSE-LSA + IMCRA), and optional RFML (`STFT-CNN`, `WBSig53`).
6. Heterogeneous & Rust-based SDR runtimes (`FutureSDR`, `embedded-hal` 1.0, `PeakRDL`).
7. Real-time embedded/kernel modularity, CDC/RDC closure, and DMA/cache coherency.
8. Brazilian academic contributions on FPGA-based SDR modeling and HDL implementation.

---

## 3. Inclusion and Exclusion Criteria

* **Included:** Peer-reviewed journal/conference papers (IEEE, ACM, IEICE, SIAM, Springer, SBrT), verified arXiv preprints (explicitly tagged `[Preprint]`), Brazilian graduate/undergraduate engineering theses/dissertations archived in institutional repositories (CAPES/BDTD/UFSC/UnB/UNICAMP), verified open-source board repositories, and normative engineering standards (IEEE, Accellera, ARM, ANSI/VITA, ABNT, JCGM).
* **Excluded:** Unverified blog claims without datasheet/equation backing, proprietary closed-source SDR codebases incompatible with `MIT OR Apache-2.0` clean-room design, and TX-only RF power amplifier literature (outside OpenStrata's RX-only scope).

---

## 4. Structured Evidence Extraction Table

| Study / Source | Type | Domain | Method / Architecture | Key Quantitative / Architectural Finding | Limitations / Caveats |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Mitola (1995)**, *IEEE Commun. Mag.* (`10.1109/35.393001`) | Primary / Foundational | SDR Architecture | Formalization of the software radio architecture & ADC placement tradeoffs | Establishes partitioning between analog RF/IF conversion and digital baseband processing based on ADC dynamic range and sampling rate. | Historical hardware assumptions; modern sub-sampling ADCs shift the boundary closer to IF/RF. |
| **Vaughan, Scott & White (1991)**, *IEEE TSP* | Primary (Peer-Reviewed) | Bandpass Sampling | Analytical derivation of uniform bandpass sampling constraints, noise folding & sensitivity | Proves minimum sampling rate is pathological under filter imperfections; derives valid Nyquist-zone intervals and noise-folding penalty. | Assumes ideal or specified preselector rejection; real SAW skirts require guard bands. |
| **Shanto (2026)**, `arXiv:2611.39349v1` | `[Preprint]` (arXiv) | Bandpass Undersampling SDR | Passive 433.92 MHz SDR ground station using 100 MS/s undersampling (9th Nyquist zone) | Confirms upright vs. inverted image rule $f_{\text{img}} = |f_c - m f_s|$, $k = \lfloor 2 f_c / f_s \rfloor + 1$; explicitly warns that omitting a preselector folds broadband noise from all Nyquist zones. | Preprint (not yet peer-reviewed); USRP N210 hardware, higher carrier frequency than 45 MHz IF. |
| **Hogenauer (1981)**, *IEEE TASSP* (`10.1109/TASSP.1981.1163535`) | Primary (Peer-Reviewed) | Multirate FPGA DSP | Cascaded Integrator-Comb (CIC) multiplierless decimator/interpolator | Derives exact bit-growth $W_{\text{cic}} = W_{\text{in}} + \lceil N\log_2(RM)\rceil$ enabling exact two's-complement wrap-around cancellation with zero multipliers. | Exhibits $\text{sinc}^N$ passband droop; requires low-rate compensation FIR for flat SDR passband. |
| **Meher et al. (2009)**, *IEEE TCAS-I* (`10.1109/TCSI.2009.2025803`) | Review / Primary | CORDIC VLSI/FPGA | 50-year synthesis of circular/hyperbolic CORDIC shift-add architectures | Pipelined circular CORDIC generates high-SFDR quadrature NCO/mixers (~96 dBc on FPGA) using shift-add stages without BRAM LUT growth; highlights mandatory $1/K_n \approx 0.607253$ scaling. | Pipeline latency scales linearly with bit width; requires quadrant mapping. |
| **Filip (2016)**, *ACM TOMS* (`10.1145/2904902`); **Olivier & Barnard (2022)** (`10.1049/sil2.12166`); **Orchard & Willson (2003)** | Primary (Peer-Reviewed) | Modern FIR & Min-Phase Factorization | Barycentric Remez + Chebyshev proxy roots; strictly PD banded Cholesky ($\gamma = \tau + \epsilon$) + Orchard–Willson | Eliminates high-order Remez instability ($N > 5000$) and collapses minimum-phase spectral factorization residual to `binary64` floor ($\sim 10^{-17}$) past the waterfall point. | Offline synthesis step; every quantized target realization must still be revalidated directly from realized $h[n]$. |
| **Hao et al. (2023)**, *IEICE Trans. Fund.* (`10.1587/transfun.2022eap1166`) | Primary (Peer-Reviewed, Lacuna) | SDR Digital Channelizer | Cascaded complementary filter bank + multiplexer stitching array | Reduces multiplication count by ~8× vs. DFTFB (75 vs. 588 mults) and ~13× vs. MPRFB (972) with ~−50 dB stopband attenuation and dynamic non-uniform reconfiguration. | Simulation-focused; power-of-two channel constraints; ideal candidate for future `XC7A50T` silicon validation. |
| **Vesma & Saramäki (2007)**, *CSSP*; **Vesma, Saramäki & Renfors (2002)** | Primary (Peer-Reviewed) | Arbitrary Resampling (ASRC) | Even-$N$ Modified Farrow ($\tilde{\mu} = \mu - 0.5$) & Transposed Farrow for decimation | Frequency-domain minimax Farrow halves subfilter mults via Type-II/IV symmetry and, cascaded behind polyphase upsampling, achieves `< -140 dB` imaging vs. `-20` to `-40 dB` for classical Lagrange. | Direct Farrow aliases during decimation; transposed Farrow is required for $f_{\text{out}} < f_{\text{in}}$. |
| **Sun et al. (2012)**, *IEEE TSP* (`10.1109/TSP.2012.2212892`, Lacuna) | Primary (Peer-Reviewed, Lacuna) | Sub-Nyquist Wideband Sensing | Multi-rate Asynchronous Sub-Nyquist Sampling (MASS) with prime-length branches + CoSaMP | Lowers mutual coherence ($\mu = 1/v$) and tolerates up to $0.8\,\mu\text{s}$ branch timing offsets without tight multi-ADC synchronization. | Requires spectral sparsity; CoSaMP compute overhead sits best on SBC hosts, not `no_std` MCU ISRs. |
| **Werner, Gardill & Hutter (2025)**, `arXiv:2502.08592` (Lacuna) | `[Preprint]` (arXiv / Lacuna) | Low-Cost SDR Direction Finding | 2-channel pseudo-coherent SDR + 8-element switched UCA + spatial-smoothing MUSIC | Achieves 4.7° MAE (12.3 dB SLL anechoic; 5 Hz real-time tracking) using only a 2-channel SDR with a central phase-reference antenna instead of an 8-channel coherent receiver. | Performance degrades under severe dynamic multipath; requires mutual-coupling calibration. |
| **Holighaus et al. (2013)**, *IEEE TASLP*; **Daubechies et al. (2011)**; **Ephraim & Malah (1985)** | Primary (Peer-Reviewed) | Time-Frequency & Voice Denoising | Invertible NSGT/sliCQT, Synchrosqueezing (SST), MMSE-LSA ($E_1(\nu)$ + DD SNR) | Delivers machine-precision invertible variable-Q transforms, sharp chirp ridge reconstruction, and musical-noise-free weak-signal voice enhancement. | Requires locked FI/TI phase convention and IMCRA/Min-Stats noise tracking for non-stationary noise. |
| **Jung, Woo & Mukhopadhyay (2023)**, *IEEE Access* (`10.1109/ACCESS.2023.3344175`, Lacuna); **Boegner et al. (2022)** (`arXiv:2211.10335`, Lacuna) | Peer-Reviewed & `[Preprint]` (Lacuna) | Optional Wideband RFML | 16-bit quantized STFT-CNN AMC; `WBSig53`/`TorchSig` spectrogram object detection | 16-bit STFT-CNN cuts power 19× and memory 50× vs. 32-bit time-domain CNN (79% @ 0 dB SNR); DETR-B4-Nano reaches 86.98% mAP wideband detection on `WBSig53`. | Statistical/synthetic training ceilings; strictly isolated to optional SBC/host analytics outside deterministic DSP. |
| **Volz, Koch & Bloessl (2023)**, *ACM MobiCom* (`10.1145/3570361.3614084`) | Primary (Peer-Reviewed Demo) | Heterogeneous Rust SDR | `FutureSDR` async Rust runtime + dynamic FPGA offload (`Block`/`Kernel` + circuit/FPGA DMA buffers) | Demonstrates one portable Rust SDR receiver executing across laptop, browser/WASM, and FPGA SoC with zero-copy custom buffers. | Targets `std` hosts (Linux/WASM/desktop), motivating OpenStrata's `no_std` `SignalStage` core + `FutureSDR` SBC adapter. |
| **Cummings (2002, 2008)**; **Parhi (1999)**; **Parnas (1972)**; **Wilhelm et al. (2008)** | Primary / Canonical | FPGA CDC, VLSI & RT Systems | Gray async FIFO, $T_\infty$/folding, Information Hiding, static WCET vs. empirical profiling | Establishes safe multi-bit CDC, PPA-optimal DSP pipelining, anti-bloat layering, and strict separation of empirical latency from WCET proofs. | Demands upfront contract governance and target-specific STA closure. |
| **Franz (2026)** (UFSC); **Rigo (2019)** (UFSC); **Lima (2006)** (UnB); **UNICAMP FT** | National Academic (Brazil) | FPGA SDR & High-Speed PCB | Python-to-HDL FPGA SDR modeling, high-speed SDR PCB SI, reconfigurable SDR architecture | Establishes Brazilian academic terminology, Python-to-HDL validation discipline, and FPGA SDR PCB signal-integrity practices. | Single-board / thesis scope without multi-vendor FuseSoC/SystemRDL/Rust `no_std` contracts. |

---

## 5. Thematic Synthesis (Confidence-Graded)

### Theme A — IF Bandpass Undersampling vs. Direct Sampling (`High Confidence`)
Analytical theory (Vaughan et al., 1991) and recent empirical SDR ground stations (Shanto, 2026 `[Preprint]`) confirm that 3rd-Nyquist-zone undersampling of the 41.25–45.75 MHz SAW IF at 36–40 MSPS is mathematically sound and avoids spectral inversion ($k = 3$ odd), provided out-of-band noise is rejected pre-ADC and an external low-jitter crystal oscillator clocks the ADC directly.

### Theme B — Hardware-Efficient Multi-Vendor DDC & Modern FIR Co-Design (`High Confidence`)
Combining CORDIC NCO (Meher et al., 2009), exact-width Hogenauer CIC (1981), Filip (2016) / Householder-QR WLS / strictly PD minimum-phase compensation FIRs (Olivier & Barnard, 2022; Orchard & Willson, 2003), and Vaidyanathan–Nguyen Half-Band / IFIR / FRM / Iterated FFA scales cleanly from `LFE5U-25F` (28 DSPs) to `XC7A50T` (120 `DSP48E1` + dual Gigabit PHYs). Cascaded complementary channelizers (Hao et al., 2023) provide a strong roadmap for multi-channel `XC7A50T` builds (`Medium Confidence` pending silicon benchmarks).

### Theme C — Arbitrary Resampling, Positive-Definite Adaptive/Bayesian DSP & Time-Frequency Processing (`High Confidence`)
Frequency-domain Vesma–Saramäki Modified/Transposed Farrow ASRC, QR-RLS, Joseph/SR-KF/SR-UKF (with NIS/NEES checks), shift-invariant SWT/DT-CWT, and Ephraim–Malah MMSE-LSA resolve real-world SDR clock drift, RFI, Doppler, and weak-signal voice degradation without the numerical breakdown of textbook shortcuts. Multi-antenna switched-UCA MUSIC DF (Werner et al., 2025 `[Preprint]`) and MASS sub-Nyquist sensing (Sun et al., 2012) offer compelling `Medium-to-High Confidence` expansion paths on `XC7A50T` + Linux SBCs.

### Theme D — Heterogeneous Rust SDR & Deterministic vs. ML Isolation (`High Confidence`)
Separating pure `no_std` `SignalStage` kernels (`crates/sdr-dsp`) from `FutureSDR` SBC flowgraphs and strictly confining RFML (`STFT-CNN`, `WBSig53`) to optional Layer 4 consumers preserves bit-exact metrology while unlocking modern wideband spectrum intelligence on Orange Pi / Rockchip hosts.

---

## 6. Reproducible Search Log

| Database / Source | Date Searched | Query String | Scope / Filters | Outcome |
| :--- | :---: | :--- | :--- | :--- |
| **arXiv (via Web)** | 2026-12-13 | `site:arxiv.org "bandpass sampling" OR "undersampling" "software defined radio"` & `"CIC filter" compensation FPGA SDR` | All years, English | Retrieved `arXiv:2611.39349v1`, `arXiv:2608.16151v1`, `arXiv:2611.09461v1`, `arXiv:2008.12404v1`, `arXiv:1605.03505v1` |
| **Lacuna Research Search** | 2026-12-13 / 2026-12-14 | `software defined radio FPGA digital down converter DSP`, `compressed sensing wideband spectrum sensing cognitive radio SDR sub-Nyquist`, `DOA estimation MUSIC ESPRIT phased array SDR beamforming FPGA`, `time-frequency wavelet synchrosqueezing RF signal denoising modulation classification SDR` | OpenAlex / DBLP / IEEE / IEICE / arXiv | Retrieved and inspected full context for Hao et al. (2023, IEICE), Sun et al. (2012, IEEE TSP), Werner et al. (2025, `arXiv:2502.08592`), Jung et al. (2023, IEEE Access), Boegner et al. (2022, `arXiv:2211.10335`) |
| **IEEE / ACM / SIAM Primary Literature** | 2026-12-13 / 2026-12-14 | Verified citations across FIR/phase, Farrow/B-spline/GPR/CS, Adaptive/Kalman/Array, and TF/Wavelets/Enhancement | Peer-reviewed primary papers | Verified DOIs, volumes, pages, and invariants |
| **CAPES / BDTD / SBrT / UFSC / UnB / UNICAMP** | 2026-12-13 | `"Rádio Definido por Software" FPGA` + `"filtro CIC" OR "subamostragem"` across Brazilian institutional repositories | Portuguese, Brazil | Verified UFSC (Franz 2026; Rigo 2019), UnB (Lima 2006), UNICAMP FT, SBrT Digital Library |
| **GitHub MCP (`wuxx/icesugar-pro`, `wuxx/Colorlight-FPGA-Projects`, `litex-hub/litex-boards`)** | 2026-12-13 / 2026-12-14 | Board repo inventories + `.lpf` / `xc7a50t` / `colorlight_i9plus` cross-checks | Official Muse Lab & LiteX repos | Verified `iCESugar-Pro v1.3` (`LFE5U-25F-6BG256C`) and `Colorlight i9+ v6.1` (`XC7A50T-1FGG484`, 120 `DSP48E1`, 2× `B50612D`, CH347 Ext-Board) |
| **Context7 MCP** | 2026-12-13 / 2026-12-14 | `/rust-embedded/embedded-hal`, `/rust-embedded/linux-embedded-hal`, `/futuresdr/futuresdr`, `/systemrdl/peakrdl` | Official library docs | Verified `I2c`/`SpiDevice`, `I2cdev`/`SpidevDevice`, `FutureSDR` `Kernel`/circuit/FPGA buffers, and `PeakRDL-regblock` `hwif_in`/`hwif_out` CLI & SV semantics |
