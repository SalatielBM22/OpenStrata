# System Variants and Invariants

> **Status:** `[WIP, Work In Progress]` — Normative Engineering Baseline

A disciplined engineering system explicitly separates **Invariants** (properties that MUST hold across every board, target, and algorithm revision) from **Variants** (axes intentionally designed to change behind Parnas information-hiding boundaries).

---

## Part I — Non-Negotiable System Invariants

### I1. Architectural & Dependency Invariants
* **I1.1 Strict Dependency Direction:** `crates/sdr-core`, `crates/sdr-dsp`, `crates/driver-tuner-fi12xx`, `crates/frontend-*`, and `crates/driver-fpga-ddc` MUST compile cleanly for host (`x86_64`/`aarch64`) and bare-metal `no_std` targets with zero dependency on `esp-idf-*`, `embassy-*`, `stm32*`, or `libc`.
* **I1.2 Zero Vendor Primitives in `rtl/core/`:** Files under `rtl/core/` (both hand-authored SystemVerilog and Amaranth-generated DSP modules) MUST NOT instantiate `EHXPLLL`, `MULT18X18`, `ALU54D`, `rPLL`, `DSP48E1`, `MMCME2_ADV`, `RAMB36E1`, `ALTPLL`, or any vendor-encrypted IP.
* **I1.3 Single Source of Truth per Boundary:** Register definitions exist authoritatively only in `spec/ddc_csr.rdl`; wire schemas exist only under `spec/`. Handwritten duplicate address tables are forbidden.
* **I1.4 File-Size & Anti-Bloat Budget:** Source files target 150–400 LOC; crossing 600–800 LOC (excluding generated files or LUTs) blocks merge until decomposed along a cohesive responsibility axis.
* **I1.5 Stratified License Purity (`LICENSING.md` / `REUSE.toml`):** Every file MUST carry an explicit SPDX header matching its boundary tier: **`MPL-2.0`** (`crates/sdr-dsp`, `targets/`, `sim/cocotb`, `sim/oracles`), **`CERN-OHL-W-2.0`** (`hardware/`, `rtl/`, `sim/formal`), and **`Apache-2.0`** (`spec/`, `crates/sdr-core`, `crates/driver-*`, `crates/frontend-*`, `docs/`). `Apache-2.0` crates MUST NOT depend on `MPL-2.0` crates, and no `GPL`/`AGPL` code may be copied into the repository.

### I2. RF & Bandpass Sampling Invariants
* **I2.1 Alias-Free Nyquist Zone Placement:** For an IF passband $[f_L, f_H]$ with bandwidth $B = f_H - f_L$, the ADC sampling frequency $f_s$ MUST satisfy Vaughan's (1991) bandpass sampling constraint with explicit guard bands for the SAW transition skirts:
  $$\frac{2 f_H}{n} \le f_s \le \frac{2 f_L}{n - 1}, \quad n \in \mathbb{Z}^+, \; 1 \le n \le \left\lfloor \frac{f_H}{B} \right\rfloor$$
  and MUST record spectral inversion flag (`is_inverted = (zone % 2 == 0)`) in the baseband metadata contract.
* **I2.2 Dedicated Low-Jitter ADC Clocking:** The ADC sample clock MUST NOT be sourced from an internal FPGA PLL (`EHXPLLL`/`rPLL`/`MMCME2_ADV`) for IF undersampling at ~45 MHz. Aperture jitter $\sigma_t$ bounds achievable SNR according to:
  $$\text{SNR}_{\text{jitter}} = -20\log_{10}(2 \pi f_{\text{IF}} \sigma_t)$$
  requiring an external low-phase-noise crystal oscillator feeding the ADC and FPGA dedicated clock pin (`PCLK` on ECP5; `MRCC`/`SRCC` on Artix-7 `XC7A50T`) in parallel.
* **I2.3 Controlled RF AGC Bias:** No analog front-end bring-up may operate with an unpolarized/floating RF AGC node; AGC voltage MUST be bounded within the tuner datasheet window to avoid LNA cutoff or IMD3 overload.

### I3. Fixed-Point, RTL & Hardware Verification Invariants
* **I3.1 Exact Hogenauer CIC Bit-Growth:** Every $N$-stage CIC decimator with decimation ratio $R$ and differential delay $M$ MUST maintain exact internal two's-complement register width:
  $$W_{\text{cic}} = W_{\text{in}} + \left\lceil N \log_2(R \cdot M) \right\rceil$$
  Modulo wrap-around is permitted **strictly** inside the exact-width CIC integrators/combs and forbidden everywhere else.
* **I3.2 Zero Silent Truncation or Wrap-Around:** Outside CIC stages, every fixed-point width reduction MUST apply **convergent round-half-to-even** (`guard`/`round`/`sticky`) or TPDF dither (audio output) paired with **explicit symmetric saturation**.
* **I3.3 Strict Synchronous RTL, Hybrid Gateware Discipline (`ADR-0007`) & Zero Unsynchronized Crossings:**
  * Hand-authored SystemVerilog uses `always_ff @(posedge clk)` (`<=`) and `always_comb` (`=` with full top-of-block default assignments), passing `verilator --lint-only -Wall` with zero warnings.
  * Amaranth-generated DSP datapaths MUST use `amaranth.lib.wiring` (`Signature`/`Component`), consume pre-quantized integer manifests from `sim/oracles/` (zero silent re-quantization), follow synchronous-reset discipline on DSP/BRAM paths, and pass post-synthesis utilization audits confirming DSP/BRAM inference without LUT leakage.
  * Multi-bit Clock Domain Crossings (e.g., `adc_clk` $\leftrightarrow$ `host_bus_clk`) MUST use a hand-authored SystemVerilog Gray-code asynchronous FIFO (Cummings SNUG 2002) with verified pointer synchronization; 2-FF synchronizers are strictly limited to single-bit control signals.
  * Every clock domain MUST implement async-assert, sync-deassert reset sequencing with explicit RDC isolation and zero combinational clock gating (`clk & en` forbidden).
* **I3.4 Bit-Exact `0 LSB` Oracle Parity:** Every RTL DSP block (SystemVerilog or Amaranth-generated) MUST match its bit-exact fixed-point golden model with **0 LSB discrepancy**, and the golden model's transfer error MUST be audited against a `>128-bit` quantized-input oracle (`mpmath` `mp.dps >= 50` or Julia `BigFloat`).

### I4. Real-Time Software, Advanced DSP & Numerical Invariants
* **I4.1 Zero Allocation & Zero Locks in Real-Time Callbacks:** Hard real-time ISRs, DMA callbacks, and the DSP processing loop MUST perform zero heap allocations, zero blocking mutexes, and zero blocking I/O.
* **I4.2 Cache-Line-Aligned DMA Coherency:** Non-coherent DMA buffers MUST be aligned and padded to full target cache-line boundaries (64 B on ESP32-P4/ARM64/RISC-V; 32 B on Cortex-M7) with explicit `Clean`/`Invalidate` + hardware memory barriers, or reside in verified non-cacheable SRAM/MPU regions.
* **I4.3 Denormal & Non-Finite Protection:** Every floating-point feedback filter (IIR, PLL/Costas loop, AGC, Kalman/adaptive loop) in `sdr-dsp` MUST include a portable denormal guard and block-boundary `NaN`/`Inf` sanitization.
* **I4.4 Independent Realization Verification & Minimum-Phase Rigor:** Every quantized or sparse FIR (`f32`/`Q1.23`/`Q1.15`/CSD) is certified directly from realized $h[n]$ on a dense grid ($\ge 8N\text{–}16N$). Minimum-phase spectral factorization enforces strict positive-definiteness ($W = G + (\tau + \epsilon)I$), root-free **Schur–Cohn** verification, and zero-FFT **Kolmogorov Simpson 1/3** oracle independence.
* **I4.5 Positive-Definiteness, Midpoint Farrow & Frame-Invertibility:** Adaptive/Bayesian filters use **QR-RLS** and **Joseph / SR-KF / SR-UKF** (audited by **NIS/NEES**); even-length Modified Farrow structures center $\tilde{\mu} = \mu - 0.5 \in [-0.5, 0.5)$ and use Transposed Farrow for arbitrary decimation; STFT/WOLA locks **Frequency-Invariant (FI)** phase convention with `> 120 dB` (`f32`) / `> 290 dB` (`f64`) unmodified round-trip SNR.
* **I4.6 Deterministic Physics vs. Statistical/Neural Boundary:** Compressed Sensing, GPR, and RFML classifiers (`STFT-CNN`, `WBSig53`) are strictly excluded from deterministic Layer 0–3 metrology and confined to optional Layer 4 SBC/host nodes with explicit sparsity/OOD audits.
* **I4.7 BMOA Numerical Attribution & ABNT Metrology:** Numerical discrepancies across ISAs/compilers are attributed via BMOA (`<B, M, O>`) over quantized inputs $x_q$, never conflated with performance benchmarks. Technical report metrics follow ABNT NBR 5891:2014 half-to-even rounding with explicit SI/RF units.
* **I4.8 Fallible Boundary & Parse-Don't-Validate:** Untrusted external inputs (I2C/SPI reads, CSR values, network packets, user frequencies) are parsed once at the boundary into validated newtypes returning `Result<T, Error>` (`#[non_exhaustive]`).

---

## Part II — Explicit System Variants (Designed Axes of Change)

| Axis | Name | Baseline / Primary Configuration | Supported & Planned Variants | Isolation Boundary |
| :--- | :--- | :--- | :--- | :--- |
| **V1** | **RF Analog Front-End** | Salvaged FI12xx-class TV Can Tuner (`TDA9800T` + `M1967D` SAW, 41.25–45.75 MHz IF, I2C PLL) | Direct-conversion RFICs (e.g., R820T2/R860, MAX2837, AD9361), direct HF sampling front-end (0–30 MHz + LPF), switched-UCA 2-channel DF array, mock/file RF source | `RfFrontend` trait (`crates/sdr-core`) + Layer 3 drivers (`Apache-2.0`) |
| **V2** | **ADC & Sampling Regime** | 12-bit 65 MSPS parallel CMOS ADC (`AD9226`) + 36/40 MHz XO (3rd Nyquist zone undersampling) | 10–14 bit parallel CMOS/LVDS ADCs (AD9280, LTC2208, ADS4126), dual-ADC coherent capture (`XC7A50T`), direct baseband I/Q ADC, internal MCU ADC (Phase 1 only) | `rtl/targets/<board>/adc_if` + `SampleClockConfig` |
| **V3** | **FPGA Silicon & Board** | **Muse Lab iCESugar-Pro v1.3 + Dock** (`Lattice LFE5U-25F-6BG256C`, 24k LUT4, 28 sysDSP, 56 EBR) | **Muse Lab Colorlight i9+ v6.1 + Ext-Board** (`AMD/Xilinx Artix-7 XC7A50T-1FGG484`, 120 `DSP48E1`, 2,700 Kbit BRAM, 2× GbE RGMII, `openXC7`/Vivado), Sipeed Tang Primer 25K (`GW5A-LV25MG121`), generic Xilinx 7-Series/Zynq, Intel/Altera Cyclone V/10 | `rtl/targets/<target>/` (`CERN-OHL-W-2.0`) + FuseSoC target selection |
| **V4** | **FPGA $\leftrightarrow$ Host Transport** | SPI Master/Slave (CSR control) + SPI / I2S / PARLIO GDMA (I/Q stream) | **Direct Gigabit Ethernet RGMII VITA-49.2 UDP** (`Colorlight i9+ XC7A50T` dual `B50612D`), QSPI, AXI4-Lite + AXI-DMA (Zynq/SoC), Linux `spidev`/IIO | `rtl/bridges/` + `IqStreamSource` & `ControlBus` traits |
| **V5** | **Host Compute & Runtime** | **ESP32-P4 Rev 1.3** (`riscv32imafc-esp-espidf`, FreeRTOS dual-core, `esp-rs/esp-idf`) | STM32H7/G4/U5 (`embassy-stm32` / RTIC), Orange Pi RV2 (RISC-V Linux), Orange Pi 6 Plus (CIX Sky1 ARMv9 Linux), Rockchip RK3588 (Linux + `FutureSDR`), Host CI simulator | `targets/<platform>/` adapter crates (`MPL-2.0`) |
| **V6** | **DSP Filtering, Resampling & Demodulation** | Generic `PassbandEqualizer` FIR + Static `DemodChain` (`WFM`, `NFM`, `AM`, `SSB`, `RawIQ`) | Modified/Transposed Farrow ASRC, IFIR/FRM/FFA/Hao channelizers, QR-RLS/PBFDAF RFI cancellation, SR-KF/SR-UKF Doppler tracking, MVDR/LCMV/Root-MUSIC/TLS-ESPRIT DOA, SST/SWT RFI blanking, MMSE-LSA voice enhancement, optional SBC RFML (`STFT-CNN`/`WBSig53`) | `SignalStage<In, Out>` trait (`crates/sdr-dsp`, `MPL-2.0`) & AXI4-Stream (`rtl/core/`, `CERN-OHL-W-2.0`) |
| **V7** | **Numeric Representation** | FPGA: Fixed-point `Q1.11` $\to$ exact CIC $\to$ `Q1.15` I/Q; Host: `f32` DSP + `f64` filter design | Host `Q1.15`/`Q1.31` fixed-point for FPU-less MCUs (e.g., ESP32-C6), `Double64` extended precision for high-Q / spectral-factorization metrology | Generic scalar bounds in `crates/sdr-dsp` |
