# Literature Review: Portable Multi-Vendor FPGA + Heterogeneous Host Hybrid SDR Architecture

* **Generated:** 2026-12-13 (Expanded: 2026-12-14 with Modern Complex DSP & Muse Lab Artix-7 `XC7A50T` Scope)
* **Review Type:** Scoping Review (with reproducible search protocol and confidence grading)
* **Search Window:** Foundational classics (1960–2018) + Recent state of the art (2019–2026)
* **Databases & Sources Queried:** arXiv, IEEE Xplore / DOI metadata (via Semantic Scholar / Crossref discovery), ACM Digital Library, Lacuna Research Search (OpenAlex / DBLP / IEICE / IEEE TSP / IEEE Commun. Mag. / IEEE Access / MDPI / Springer), Brazilian national repositories (Portal de Periódicos da CAPES, BDTD/IBICT, Biblioteca Digital da SBrT, Repositório Institucional UFSC, UnB, UNICAMP), and Official Vendor/Standard Bodies (Lattice, AMD/Xilinx, Espressif, Accellera, ARM, VITA, IEEE, ABNT).

---

## 1. Research Question

**Technical Scoping Framing (System / Method / Baseline / Evaluation Metric):**

* **System / Domain:** Hybrid superheterodyne Software-Defined Radio (SDR) combining an analog IF front-end (~41.25–45.75 MHz SAW passband), a multi-vendor FPGA digital down-converter (DDC spanning Lattice `LFE5U-25F` and AMD/Xilinx `XC7A50T` + Gowin/Altera templates), and heterogeneous software hosts (MCU RTOS + Linux SBCs).
* **Method / Intervention:** Bandpass undersampling + vendor-neutral SystemVerilog AXI4-Stream DDC (CORDIC NCO + exact-width Hogenauer CIC + convex/PD minimum-phase & inverse-sinc FIR + Gray CDC FIFO + SystemRDL 2.0 CSRs) coupled to a 5-layer Ports & Adapters `no_std` Rust DSP kernel incorporating Hybrid Polyphase+Farrow ASRC, QR-RLS/PBFDAF RFI cancellation, Adaptive Square-Root Kalman carrier tracking, shift-invariant SWT/Lifting QRN blanking, MMSE-LSA denoising, and optional SBC-side compressed spectrum sensing, subspace DOA, and RFML observers.
* **Comparison Baseline:** Monolithic vendor-locked FPGA SDRs (hardcoded Xilinx/Altera/Gowin IPs), 1-bit LVDS IF comparators, classical Lagrange interpolators, naive RLS/KF/PLL loops, and SDK-coupled C/C++ monoliths.
* **Evaluation Metrics:** Alias-free dynamic range (SFDR/SNR under clock jitter), worst-case Farrow imaging (`< -140 dB`), fixed-point `0 LSB` parity against `>128-bit` oracles, NIS/NEES Bayesian consistency, CRLB resolution, FPGA LUT/DSP/BRAM utilization and $F_{\max}$ STA closure, host zero-allocation real-time determinism, and cross-vendor portability effort.

---

## 2. Search Strategy

Search strings were formulated in English (international databases + Lacuna Research Search) and Portuguese (Brazilian CAPES/BDTD/SBrT/university repositories) covering seven intersecting pillars:
1. Bandpass undersampling & IF digitization for SDR.
2. Hardware-efficient FPGA DDC, modern FIR synthesis, minimum-phase spectral factorization, IFIR/FRM/FFA/MCM, and digital channelizers.
3. Deterministic fractional-delay ASRC (Modified/Transposed Farrow, B-splines) vs. nonuniform/sub-Nyquist recovery (GPR, NUFFT, Compressed Sensing).
4. Adaptive filtering (PBFDAF, QR-RLS), Bayesian carrier tracking (Square-Root/Adaptive Kalman), and array/subspace estimation (MVDR, Root-MUSIC, TLS-ESPRIT, MDL).
5. Invertible time-frequency frames (NSGT, Reassignment, SST), shift-invariant wavelets (SWT, DT-CWT, Lifting), voice denoising (MMSE-LSA/IMCRA), and hardware-aware RFML observers.
6. Heterogeneous & Rust-based SDR runtimes, real-time OS/DMA coherency, CDC/RDC closure, and open-source FPGA toolchains (`OSS CAD Suite`, `openXC7`).
7. Brazilian academic contributions on FPGA-based SDR modeling, high-speed PCB integrity, and HDL implementation.

---

## 3. Inclusion and Exclusion Criteria

* **Included:** Peer-reviewed journal/conference papers (IEEE, ACM, IEICE, Springer, MDPI, SBrT), verified arXiv preprints (explicitly tagged `[Preprint]`), Brazilian graduate/undergraduate engineering theses/dissertations archived in institutional repositories (CAPES/BDTD/UFSC/UnB/UNICAMP), and normative engineering standards (IEEE, Accellera, ARM, ANSI/VITA, ABNT, JCGM).
* **Excluded:** Unverified blog claims without datasheet/equation backing, proprietary closed-source SDR codebases incompatible with `MIT OR Apache-2.0` clean-room design, and TX-only RF power amplifier literature (outside OpenStrata's RX-only scope).

---

## 4. Structured Evidence Extraction Table

| Study / Source | Type | Domain | Method / Architecture | Key Quantitative / Architectural Finding | Limitations / Caveats |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Mitola (1995)**, *IEEE Commun. Mag.* (`10.1109/35.393001`) | Primary / Foundational | SDR Architecture | Formalization of the software radio architecture & ADC placement tradeoffs | Establishes partitioning between analog RF/IF conversion and digital baseband processing based on ADC dynamic range and sampling rate. | Historical hardware assumptions; modern sub-sampling ADCs shift the boundary closer to IF/RF. |
| **Vaughan, Scott & White (1991)**, *IEEE TSP* | Primary (Peer-Reviewed) | Bandpass Sampling | Analytical derivation of uniform bandpass sampling constraints, noise folding & sensitivity | Proves minimum sampling rate is pathological under filter imperfections; derives valid Nyquist-zone intervals and noise-folding penalty. | Assumes ideal or specified preselector rejection; real SAW skirts require guard bands. |
| **Shanto (2026)**, `arXiv:2611.39349v1` | `[Preprint]` (arXiv) | Bandpass Undersampling SDR | Passive 433.92 MHz SDR ground station using 100 MS/s undersampling (9th Nyquist zone) | Confirms upright vs. inverted image rule $f_{\text{img}} = \|f_c - m f_s\|$, $k = \lfloor 2 f_c / f_s \rfloor + 1$; explicitly warns that omitting a preselector folds broadband noise from all Nyquist zones. | Preprint (not yet peer-reviewed); USRP N210 hardware, higher carrier frequency than 45 MHz IF. |
| **Hogenauer (1981)**, *IEEE TASSP* (`10.1109/TASSP.1981.1163535`) | Primary (Peer-Reviewed) | Multirate FPGA DSP | Cascaded Integrator-Comb (CIC) multiplierless decimator/interpolator | Derives exact bit-growth $W_{\text{cic}} = W_{\text{in}} + \lceil N\log_2(RM)\rceil$ enabling exact two's-complement wrap-around cancellation with zero multipliers. | Exhibits $\text{sinc}^N$ passband droop; requires low-rate compensation FIR for flat SDR passband. |
| **Filip (2016)**, *ACM TOMS* (`10.1145/2904902`); **Wu, Boyd & Vandenberghe (1998)**; **Olivier & Barnard (2022)** (`10.1049/sil2.12166`) | Primary (Peer-Reviewed) | Modern FIR & Min-Phase Factorization | Improved Parks–McClellan (barycentric + colleague matrix), Convex Autocorrelation LP/SOCP/SDP, strictly PD banded Cholesky + Orchard–Willson | Eliminates classical Remez high-order breakdown; strict PD lifting ($\gamma = \tau + \epsilon$) past the waterfall point collapses minimum-phase factorization residual to the `f64` floor ($\sim 10^{-17}$). | Offline filter design in `f64`/`BigFloat`; quantized fixed-point realizations always require independent dense-grid revalidation. |
| **Meher et al. (2009)**, *IEEE TCAS-I* (`10.1109/TCSI.2009.2025803`) | Review / Primary | CORDIC VLSI/FPGA | 50-year synthesis of circular/hyperbolic CORDIC shift-add architectures | Pipelined circular CORDIC generates high-SFDR quadrature NCO/mixers (~96 dBc demonstrated on FPGA) using shift-add stages; highlights mandatory $1/K_n \approx 0.607253$ scaling. | Pipeline latency scales linearly with bit width; requires quadrant convergence mapping. |
| **Hao et al. (2023)**, *IEICE Trans. Fund.* (`10.1587/transfun.2022eap1166`) | Primary (Peer-Reviewed, Lacuna) | SDR Digital Channelizer | Cascaded complementary filter bank + multiplexer stitching array | Reduces multiplication count by ~8× vs. DFTFB (75 vs. 588 mults) and ~13× vs. MPRFB (972) with ~−50 dB stopband attenuation and dynamic non-uniform reconfiguration. | Simulation-focused; power-of-two channel constraints; FPGA silicon validation noted as future work. |
| **Vesma & Saramäki (2007)**, *CSSP*; **Vesma et al. (2002)**; **Unser (1999)**, *IEEE SPM* | Primary (Peer-Reviewed) | Deterministic ASRC & Splines | Frequency-domain minimax Modified/Transposed Farrow + IIR-prefiltered B-Splines | Hybrid Polyphase + Modified Farrow achieves `< -140 dB` image rejection with halved multipliers via midpoint symmetry; Transposed Farrow enables alias-free arbitrary decimation. | Direct Farrow without anti-aliasing aliases when decimating; B-splines ($n \ge 2$) require causal/anti-causal prefilter. |
| **Sun et al. (2012)**, *IEEE TSP* (`10.1109/TSP.2012.2212892`); **Hamdaoui et al. (2018)**, *IEEE Commun. Mag.* (`10.1109/MCOM.2018.1700719`) | Primary (Peer-Reviewed, Lacuna) | Sub-Nyquist Compressed Spectrum Sensing | Multi-rate Asynchronous Sub-Nyquist Sampling (MASS + CoSaMP) & block-structured weighted LASSO (wLASSO) | Exploits spectral/block sparsity to sense wideband RF with low-rate asynchronous ADCs (coherence $\mu = 1/v$, resilient to $0.8\,\mu\text{s}$ timing offsets) and lower NMSE than standard LASSO/OMP. | Strictly for sparse wideband spectrum sensing (not dense broadband baseband demodulation); wLASSO requires occupancy priors. |
| **Cheng et al. (2024)**, *Electronics* (`10.3390/electronics13071288`); **Wan & van der Merwe (2001)**; **Bar-Shalom et al. (2001)** | Primary (Peer-Reviewed, Lacuna) | Bayesian Carrier Tracking | Adaptive-Covariance Kalman Filter (AKF) with $\chi^2$ innovation stability detection + SR-KF / SR-UKF | Maintains carrier/Doppler lock under deep fading and abrupt maneuvers where PLLs and static KFs lose lock, at ~34–43% compute overhead over standard KF. | Evaluated on GPS L1 software receiver; innovation covariance window size must be tuned per channel dynamics. |
| **Holighaus et al. (2013)**, *IEEE TASLP*; **Daubechies et al. (2011)**, *ACHA*; **Selesnick et al. (2005)**; **Ephraim & Malah (1985)** | Primary (Peer-Reviewed) | Time-Frequency, Wavelets & Denoising | Invertible NSGT/sliCQT, Synchrosqueezing (SST), shift-invariant SWT/DT-CWT, MMSE-LSA + IMCRA | Provides near-machine-precision invertible log-frequency frames, sharp invertible FM/chirp ridge tracking, shift-invariant impulsive noise blanking, and musical-noise-free voice denoising. | Strict FI vs. TI STFT phase convention lock required; SST is sensitive to extreme low-SNR crossing chirps. |
| **Jung, Woo & Mukhopadhyay (2023)**, *IEEE Access* (`10.1109/ACCESS.2023.3344175`); **Boegner et al. (2022)** (`arXiv:2211.10335`) | Primary (Lacuna) + `[Preprint]` | Wideband RFML Observer | 16-bit fixed-point STFT-CNN AMC accelerator & WBSig53/TorchSig wideband spectrogram detector (`DETR` / `YOLOv5`) | 16-bit STFT-CNN achieves ~50× memory reduction & ~19× power reduction vs. 32-bit time-domain CNN (79% @ 0 dB RadioML); DETR-B4-Nano hits 86.98% detection mAP on WBSig53. | Non-deterministic inference; WBSig53 synthetic and excludes co-channel overlap — strictly isolated as optional Layer 4 observer. |
| **Volz, Koch & Bloessl (2023)**, *ACM MobiCom* (`10.1145/3570361.3614084`) | Primary (Peer-Reviewed Demo) | Heterogeneous Rust SDR | `FutureSDR` async Rust runtime + dynamic FPGA offload (ZCU111, desktop, WASM) | Demonstrates one portable Rust SDR receiver executing across laptop, browser/WASM, and FPGA SoC with custom zero-copy accelerator buffers. | Targets `std` hosts (Linux/WASM/desktop), not `no_std` MCUs directly — motivates OpenStrata's `no_std` `SignalStage` core + `FutureSDR` adapter on SBCs. |
| **Cummings (2002, 2008)**; **Parhi (1999)**; **Parnas (1972)**; **Wilhelm et al. (2008)** | Primary / Canonical | FPGA CDC, VLSI & RT Systems | Gray async FIFO, Parhi $T_\infty$/folding, Ports & Adapters, formal WCET vs. empirical profiling | Guarantees metastability-safe multi-bit CDC, Pareto-optimal FPGA DSP folding, modular anti-bloat layering, and honest latency reporting. | Demands upfront contract governance and disciplined `.lpf`/`.xdc`/`.sdc` constraint closure. |
| **Franz (2026)**, *UFSC*; **Rigo (2019)**, *UFSC*; **Lima (2006)**, *UnB* | National Academic (Brazil) | Brazilian FPGA SDR & PCB SI | Python-to-HDL FPGA SDR modeling, high-speed FPGA PCB integrity, reconfigurable SDR architecture | Validates golden-model-to-HDL verification, transmission-line PCB rules for FPGA SDRs, and Portuguese canonical SDR taxonomy. | Single-board / academic scope without multi-vendor FuseSoC/SystemRDL/Rust `no_std` abstraction. |

---

## 5. Thematic Synthesis (Confidence-Graded)

### Theme A — IF Bandpass Undersampling vs. Direct Sampling (`High Confidence`)
Replicated analytical theory (Vaughan et al., 1991) and recent empirical SDR testbeds (Shanto, 2026 `[Preprint]`) confirm that sampling a SAW-filtered ~41.25–45.75 MHz IF at 36–40 MSPS inside the 3rd Nyquist zone is mathematically sound, avoids spectral inversion ($k = 3$ odd), and eases FPGA timing closure — subject strictly to post-SAW out-of-band noise rejection and a dedicated external low-jitter XO.

### Theme B — Modern FIR, Spectral Factorization & Multi-Vendor FPGA Scaling (`High Confidence`)
Pairing a vendor-neutral AXI4-Stream DDC (CORDIC NCO + exact-width Hogenauer CIC + convex/PD minimum-phase or inverse-sinc FIR) with FuseSoC/SystemRDL allows the exact same RTL core to run cleanly on **Muse Lab iCESugar-Pro (`LFE5U-25F`, 28 sysDSP)** using folded/MCM/IFIR techniques and scale directly onto **Muse Lab Colorlight i9+ (`XC7A50T`, 120 `DSP48E1` with native pre-adders + dual Gigabit RGMII)** under either `openXC7` or Vivado.

### Theme C — Deterministic ASRC vs. Statistical/Compressed/RFML Processing (`High Confidence`)
A strict architectural boundary separates **deterministic bandlimited physics** (Hybrid Polyphase + Modified/Transposed Farrow ASRC achieving `< -140 dB` imaging, NOLA STFT, and exact fixed-point FIR/CIC) from **statistical/Bayesian estimation** (QR-RLS, Adaptive SR-KF carrier tracking, MVDR/Root-MUSIC/TLS-ESPRIT, GPR/CS spectrum sensing) and **non-deterministic RFML observers** (16-bit STFT-CNN / WBSig53 spectrogram detectors). This prevents statistical bias or neural hallucinations from ever corrupting deterministic demodulation or metrology.

### Theme D — Heterogeneous Portable Rust SDR Software (`Medium-to-High Confidence`)
Layering a pure `#![no_std]` `#![forbid(unsafe_code)]` `SignalStage` core (`crates/sdr-dsp`) beneath thin platform adapters (`esp-rs/esp-idf` for ESP32-P4 Rev 1.3, `embassy-stm32`/RTIC for STM32, and `linux-embedded-hal` + `FutureSDR` for Orange Pi RV2 / 6 Plus / RK3588) closes the gap between bare-metal MCUs and `std` heterogeneous SDR runtimes.

---

## 6. Reproducible Search Log

| Database / Source | Date Searched | Query String | Scope / Filters | Outcome |
| :--- | :---: | :--- | :--- | :--- |
| **arXiv (via Web)** | 2026-12-13 | `site:arxiv.org "bandpass sampling" OR "undersampling" "software defined radio"` & `"CIC filter" compensation FPGA SDR` | All years, English | Retrieved `arXiv:2611.39349v1`, `arXiv:2608.16151v1`, `arXiv:2611.09461v1`, `arXiv:2008.12404v1`, `arXiv:1605.03505v1` |
| **Lacuna Research Search** | 2026-12-13 | `software defined radio FPGA digital down converter DSP` & `FutureSDR OR channelizer CIC CORDIC` | OpenAlex / IEICE | Retrieved Hao et al. (2023, IEICE, DOI `10.1587/transfun.2022eap1166`) |
| **Lacuna Research Search** | 2026-12-14 | `compressed sensing wideband spectrum sensing SDR sub-Nyquist recovery` | IEEE TSP / IEEE Commun. Mag. | Retrieved Sun et al. (2012, DOI `10.1109/TSP.2012.2212892`) & Hamdaoui et al. (2018, DOI `10.1109/MCOM.2018.1700719`) |
| **Lacuna Research Search** | 2026-12-14 | `"Kalman filter" carrier frequency offset OR phase tracking software defined radio OR GNSS` | OpenAlex / MDPI | Retrieved Cheng et al. (2024, DOI `10.3390/electronics13071288`) |
| **Lacuna Research Search** | 2026-12-14 | `time-frequency wavelet synchrosqueezing RF signal denoising modulation classification SDR` | IEEE Access / arXiv | Retrieved Jung et al. (2023, DOI `10.1109/ACCESS.2023.3344175`) & Boegner et al. (2022, `arXiv:2211.10335`) |
| **CAPES / BDTD / SBrT / UFSC / UnB / UNICAMP** | 2026-12-13 | `"Rádio Definido por Software" FPGA` + `"filtro CIC" OR "subamostragem"` | Portuguese, Brazil | Verified UFSC (Franz 2026; Rigo 2019), UnB (Lima 2006), UNICAMP FT, SBrT Digital Library |
| **GitHub MCP (`wuxx/icesugar-pro` & `wuxx/Colorlight-FPGA-Projects` & `litex-hub/litex-boards`)** | 2026-12-13 to 2026-12-14 | Repo tree, `.lpf` search, `colorlight_i9plus_v6.1.md`, `litex_boards/platforms/colorlight_i9plus.py`, `openXC7` repos | Official Muse Lab & community board repos | Verified `LFE5U-25F-6BG256C` (`P6`/`B9`/`A9`/`A11-A12`) & `XC7A50T-1FGG484` (Colorlight i9+ v6.1 + `i9plus-extboard`, CH347, 2× `B50612D`, 8 MB SDRAM whole-word caveat, `openXC7` support) |
| **Context7 MCP** | 2026-12-13 | `embedded-hal` 1.0 & `linux-embedded-hal` | Official crate docs | Verified `I2c`, `SpiDevice`, `I2cdev`, `SpidevDevice` contracts |
