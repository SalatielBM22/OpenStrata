# System Variants and Invariants

> **Status:** `[WIP, Work In Progress]` — Normative Engineering Baseline

A disciplined engineering system explicitly separates **Invariants** (properties that MUST hold across every board, target, and algorithm revision) from **Variants** (axes intentionally designed to change behind Parnas information-hiding boundaries).

---

## Part I — Non-Negotiable System Invariants

### I1. Architectural & Dependency Invariants
* **I1.1 Strict Dependency Direction:** `crates/sdr-core`, `crates/sdr-dsp`, `crates/driver-tuner-fi12xx`, and `crates/driver-fpga-ddc` MUST compile cleanly for host (`x86_64`/`aarch64`) and bare-metal `no_std` targets with zero dependency on `esp-idf-*`, `embassy-*`, `stm32*`, or `libc`.
* **I1.2 Zero Vendor Primitives in `rtl/core/`:** Files under `rtl/core/` MUST NOT instantiate `EHXPLLL`, `MULT18X18`, `ALU54D`, `rPLL`, `DSP48E1`, `MMCME2_ADV`, `ALTPLL`, or any vendor-encrypted IP.
* **I1.3 Single Source of Truth per Boundary:** Register definitions exist authoritatively only in `spec/ddc_csr.rdl`; wire schemas exist only under `spec/`. Handwritten duplicate address tables are forbidden.
* **I1.4 File-Size & Anti-Bloat Budget:** Source files target 150–400 LOC; crossing 600–800 LOC (excluding generated files or LUTs) blocks merge until decomposed along a cohesive responsibility axis.
* **I1.5 License Purity:** All first-party code and vendored dependencies MUST remain compatible with **`MIT OR Apache-2.0`**.

### I2. RF & Bandpass Sampling Invariants
* **I2.1 Alias-Free Nyquist Zone Placement:** For an IF passband $[f_L, f_H]$ with bandwidth $B = f_H - f_L$, the ADC sampling frequency $f_s$ MUST satisfy Vaughan's (1991) bandpass sampling constraint with explicit guard bands for the SAW transition skirts:
  $$\frac{2 f_H}{n} \le f_s \le \frac{2 f_L}{n - 1}, \quad n \in \mathbb{Z}^+, \; 1 \le n \le \left\lfloor \frac{f_H}{B} \right\rfloor$$
  and MUST record spectral inversion flag (`is_inverted = (zone % 2 == 0)`) in the baseband metadata contract.
* **I2.2 Dedicated Low-Jitter ADC Clocking:** The ADC sample clock MUST NOT be sourced from an internal FPGA PLL (`EHXPLLL`/`rPLL`/`MMCME2_ADV`) for IF undersampling at ~45 MHz. Aperture jitter $\sigma_t$ bounds achievable SNR according to:
  $$\text{SNR}_{\text{jitter}} = -20\log_{10}(2 \pi f_{\text{IF}} \sigma_t)$$
  requiring an external low-phase-noise crystal oscillator feeding the ADC and an FPGA dedicated clock pin (`PCLK` on ECP5; `MRCC`/`SRCC` on Artix-7) in parallel.
* **I2.3 Controlled RF AGC Bias:** No analog front-end bring-up may operate with an unpolarized/floating RF AGC node; AGC voltage MUST be bounded within the tuner datasheet window to avoid LNA cutoff or IMD3 overload.

### I3. Fixed-Point, RTL & Hardware Verification Invariants
* **I3.1 Exact Hogenauer CIC Bit-Growth:** Every $N$-stage CIC decimator with decimation ratio $R$ and differential delay $M$ MUST maintain exact internal two's-complement register width:
  $$W_{\text{cic}} = W_{\text{in}} + \left\lceil N \log_2(R \cdot M) \right\rceil$$
  Modulo wrap-around is permitted **strictly** inside the exact-width CIC integrators/combs and forbidden everywhere else.
* **I3.2 Zero Silent Truncation or Wrap-Around:** Outside CIC stages, every fixed-point width reduction MUST apply **convergent round-half-to-even** (`guard`/`round`/`sticky`) or TPDF dither (audio output) paired with **explicit symmetric saturation**.
* **I3.3 Strict Synchronous RTL & Zero Unsynchronized Crossings:**
  * Sequential blocks use `always_ff @(posedge clk)` with non-blocking `<=`; combinational blocks use `always_comb` with blocking `=` and full top-of-block default assignments (`verilator --lint-only -Wall` with zero warnings).
  * Multi-bit Clock Domain Crossings (e.g., `adc_clk` $\leftrightarrow$ `host_bus_clk`) MUST use a Gray-code asynchronous FIFO (Cummings SNUG 2002) with verified pointer synchronization; 2-FF synchronizers are strictly limited to single-bit control signals.
  * Every clock domain MUST implement async-assert, sync-deassert reset sequencing with explicit RDC isolation and zero combinational clock gating (`clk & en` forbidden).
* **I3.4 Bit-Exact `0 LSB` Oracle Parity:** Every RTL DSP block MUST match its bit-exact fixed-point golden model with **0 LSB discrepancy**, and the golden model's transfer error MUST be audited against a `>128-bit` quantized-input oracle (`mpmath` `mp.dps >= 50` or Julia `BigFloat`).

### I4. Real-Time Software, Numerical & Memory Invariants
* **I4.1 Zero Allocation & Zero Locks in Real-Time Callbacks:** Hard real-time ISRs, DMA callbacks, and the DSP processing loop MUST perform zero heap allocations, zero blocking mutexes, and zero blocking I/O.
* **I4.2 Cache-Line-Aligned DMA Coherency:** Non-coherent DMA buffers MUST be aligned and padded to full target cache-line boundaries (64 B on ESP32-P4/ARM64/RISC-V; 32 B on Cortex-M7) with explicit `Clean`/`Invalidate` + hardware memory barriers, or reside in verified non-cacheable SRAM/MPU regions.
* **I4.3 Denormal & Non-Finite Protection:** Every floating-point feedback filter (IIR, PLL/Costas loop, Kalman filter, AGC) in `sdr-dsp` MUST include a portable denormal guard and block-boundary `NaN`/`Inf` sanitization.
* **I4.4 BMOA Numerical Attribution & ABNT Metrology:** Numerical discrepancies across ISAs/compilers are attributed via BMOA (`<B, M, O>`) over quantized inputs $x_q$, never conflated with performance benchmarks. Technical report metrics follow ABNT NBR 5891:2014 half-to-even rounding with explicit SI/RF units.
* **I4.5 Fallible Boundary & Parse-Don't-Validate:** Untrusted external inputs (I2C/SPI reads, CSR values, network packets, user frequencies) are parsed once at the boundary into validated newtypes returning `Result<T, Error>` (`#[non_exhaustive]`).

### I5. Modern Complex DSP Mathematical & Statistical Invariants
* **I5.1 Deterministic Physics vs. Statistical / RFML Boundary:** Never deploy neural/generative or sparse $L_1$ solvers in place of deterministic bandlimited filters on the primary demodulation chain where machine-precision linearity and zero statistical bias are required.
* **I5.2 Strict Positive-Definiteness & Realized Revalidation:** Minimum-phase spectral factorization lifts strictly past the Olivier–Barnard waterfall point ($\gamma = \tau + \epsilon$) and certifies zero confinement via Schur–Cohn; adaptive RLS and Kalman/UKF estimators enforce $\mathbf{P} \succ 0$ via **QR-RLS**, **Joseph form**, or **SR-KF/SR-UKF** (with NIS/NEES consistency checks); GPR uses Cholesky factorization exclusively. Every quantized or pruned FIR realization is re-verified independently on a dense frequency grid.
* **I5.3 Exact Farrow Symmetry & Anti-Aliased Decimation:** Even-length Modified Farrow filters center $\tilde{\mu} = \mu - 0.5 \in [-0.5, 0.5)$ for Type-II/IV subfilter symmetry; arbitrary decimation ($f_{\text{out}} < f_{\text{in}}$) uses **Transposed Farrow**; B-splines ($n \ge 2$) apply exact causal/anti-causal IIR prefiltering.
* **I5.4 Time-Frequency Convention Lock & Shift-Invariance:** STFT/ISTFT stages lock the **Frequency-Invariant (`FI`)** phase convention and achieve unmodified NOLA round-trip `> 120 dB` (`f32`) / `> 290 dB` (`f64`). Impulsive QRN blanking and transient detection use shift-invariant **SWT** or **DT-CWT** (never shift-variant critically decimated DWT).

---

## Part II — Explicit System Variants (Designed Axes of Change)

| Axis | Name | Baseline / Primary Configuration | Supported & Planned Variants | Isolation Boundary |
| :---: | :--- | :--- | :--- | :--- |
| **V1** | **RF Analog Front-End** | Salvaged FI12xx-class TV Can Tuner (`TDA9800T` + `M1967D` SAW, 41.25–45.75 MHz IF, I2C PLL) | Direct-conversion RFICs (R820T2/R860, MAX2837, AD9361), direct HF sampling front-end (0–30 MHz + LPF), phase-coherent multi-tuner array, mock/file source | `RfFrontend` trait (`crates/sdr-core`) + Layer 3 drivers |
| **V2** | **ADC & Sampling Regime** | 12-bit 65 MSPS parallel CMOS ADC (`AD9226`) + 36/40 MHz XO (3rd Nyquist zone undersampling) | 10–14 bit parallel CMOS/LVDS ADCs (AD9280, LTC2208, ADS4126), dual-ADC coherent array, internal MCU ADC (Phase 1 CVBS validation only) | `rtl/targets/<board>/adc_if` + `SampleClockConfig` |
| **V3** | **FPGA Silicon & Board** | **Muse Lab iCESugar-Pro v1.3 + Dock** (`Lattice LFE5U-25F-6BG256C`, 24k LUT4, 28 sysDSP, 56 EBR) | **Muse Lab Colorlight i9+ v6.1 + Ext-Board** (`AMD/Xilinx Artix-7 XC7A50T-1FGG484`, 120 `DSP48E1`, dual GbE, `openXC7`/Vivado), Sipeed Tang Primer 25K (`GW5A-25`), generic Xilinx 7-Series/Zynq, Altera Cyclone V/10 | `rtl/targets/<target>/` + FuseSoC target selection |
| **V4** | **FPGA $\leftrightarrow$ Host Transport** | SPI Master/Slave (CSR control) + SPI / I2S / PARLIO GDMA (I/Q stream) | Direct FPGA Gigabit RGMII UDP **VITA-49.2** (native on `Colorlight i9+ XC7A50T`), QSPI, AXI4-Lite + AXI-DMA (Zynq/SoC), Linux `spidev`/IIO | `rtl/bridges/` + `IqStreamSource` & `ControlBus` traits |
| **V5** | **Host Compute & Runtime** | **ESP32-P4 Rev 1.3** (`riscv32imafc-esp-espidf`, FreeRTOS dual-core, `esp-rs/esp-idf`) | STM32H7/G4/U5 (`embassy-stm32` / RTIC), Orange Pi RV2 (RISC-V Linux), Orange Pi 6 Plus (CIX Sky1 ARMv9 Linux), Rockchip RK3588 (Linux + `FutureSDR`), Host CI simulator | `targets/<platform>/` adapter crates |
| **V6** | **DSP Filtering, Resampling & Estimation** | VSB SAW Equalizer FIR (Min-Phase/Linear) + Static `DemodChain` (`WFM`, `NFM`, `AM`, `SSB`, `RawIQ`) | IFIR/FRM/FFA/MCM sharp filters, Hybrid Polyphase+Modified/Transposed Farrow ASRC, PBFDAF/QR-RLS RFI cancellation, SR-KF/AKF carrier tracking, SWT/Lifting QRN blanking, MMSE-LSA voice denoising, NSGT/SST ridge analysis, MVDR/Root-MUSIC/TLS-ESPRIT, CS/GPR sensing, optional SBC RFML observer | `SignalStage<In, Out>` trait (`crates/sdr-dsp`) + `docs/architecture/advanced-dsp-and-filtering-research.md` |
| **V7** | **Numeric Representation** | FPGA: Fixed-point `Q1.11` $\to$ exact CIC $\to$ `Q1.15` I/Q; Host: `f32` DSP + `f64` filter design | Host `Q1.15`/`Q1.31` fixed-point for FPU-less MCUs (e.g., ESP32-C6), `Double64` extended precision for high-Q / metrology modes | Generic scalar bounds in `crates/sdr-dsp` |
