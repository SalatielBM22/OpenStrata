# OpenStrata — Variants, Invariants & Mandatory Engineering Gates

> **Status:** `[WIP, Work In Progress]` — Normative Engineering Specification

This document formally separates **Invariants** (laws that MUST NEVER be violated across any target, board, or algorithm) from **Variants** (explicitly designed axes of variation isolated behind ports and adapters).

---

## 1. System-Wide Invariants (Non-Negotiable)

### 1.1 Software Architecture & API Invariants
- **INV-ARCH-01 (Inward Dependency Rule):** `crates/sdr-core`, `crates/sdr-dsp`, and `crates/driver-*` MUST compile with `#![no_std]` and MUST NEVER depend on `esp-idf-*`, `stm32*`, `libc`, `std` (by default), or any FPGA vendor primitive.
- **INV-ARCH-02 (Memory Safety in DSP Core):** `crates/sdr-core` and `crates/sdr-dsp` MUST enforce `#![forbid(unsafe_code)]`. All hardware FFI/MMIO/DMA `unsafe` code is quarantined inside `targets/*` behind safe, audited boundary adapters.
- **INV-ARCH-03 (No God-Files):** Source modules target **150–400 LOC**; any non-generated file exceeding **600–800 LOC** triggers mandatory decomposition before feature additions. No catch-all `utils.rs` or `misc.sv` files.
- **INV-ARCH-04 (Parse, Don't Validate & Fallible Boundaries):** Untrusted wire inputs, CLI parameters, and hardware register reads are parsed once at the boundary into strongly typed, range-validated newtypes (`FrequencyHz`, `DecimationFactor`, `AgcVoltageMv`). All fallible `no_std` APIs return `Result<T, Error>` where `Error` implements `core::error::Error` and is marked `#[non_exhaustive]`.
- **INV-ARCH-05 (Single Source of Truth — Contract First):** Register maps live exclusively in `spec/ddc_csr.rdl` (SystemRDL 2.0). Never duplicate register addresses or bitfields manually across RTL, Rust, and Markdown docs.
- **INV-ARCH-06 (One-Version Rule & Hyrum's Law Awareness):** Boundary interfaces evolve additively; internal implementation quirks are not exposed as observable API guarantees.

### 1.2 Scientific DSP & Numerical Invariants
- **INV-DSP-01 (Quantized-Input Oracle Separation):**
  - `Q1.15`, `Q1.31`, and `f32` DSP kernels MUST be validated against at least `f64` (and `>128-bit` `BigFloat`/`mpmath` for filter synthesis and critical metrology).
  - `f64` and `Double64` kernels MUST NEVER be validated against an `f64` oracle; they require a **`>128-bit`** oracle evaluated over the **exact quantized IEEE 754 input samples** $x_q$.
- **INV-DSP-02 (Zero Silent Wrap-Around & Zero Undithered Truncation):**
  - Fixed-point DSP paths (outside exact-width Hogenauer CIC stages) MUST use extended guard accumulators and explicit symmetric saturation.
  - Word-length reductions in audio/baseband output paths MUST apply convergent round-half-to-even or 2-LSB peak-to-peak **TPDF dither** (Lipshitz, Wannamaker & Vanderkooy, 1992).
- **INV-DSP-03 (BIBO Stability & Denormal Hygiene):**
  - All causal IIR poles MUST lie strictly inside $|z| < 1$ with verified margin; filters of order $N > 2$ MUST be factored into cascaded Second-Order Sections (SOS).
  - Every `f32` feedback loop MUST include a portable denormal guard and `NaN`/`Inf` boundary sanitization.
- **INV-DSP-04 (Exact Spectral & Metrological Normalization):**
  - Every FFT/PSD/SNR report MUST state window type, coherent gain / ENBW normalization, units (`dBFS`, `dBm`, `dBFS/Hz`, `Hz`, `ULP`), and round tables per **ABNT NBR 5891:2014** (preserving raw unrounded datasets).
  - Numerical deviations across SIMD/compiler builds are attributed via **BMOA (`<B, M, O>`)**, kept strictly separate from cycle/Roofline performance profiling.

### 1.3 RTL, VLSI & FPGA Hardware Invariants
- **INV-RTL-01 (Vendor-Neutral Core):** `rtl/core/` MUST contain pure synthesizable SystemVerilog (IEEE 1800-2017/2023 portable subset) with **zero** vendor primitives (`EHXPLLL`, `MULT18X18`, `rPLL`, `DSP48E1`, `ALTPLL`).
- **INV-RTL-02 (Strict Synchronous Discipline):** Separate `always_ff @(posedge clk)` (`<=`) from `always_comb` (`=` with top-of-block default assignments — zero inferred latches). Zero combinational clock gating (`clk & en` forbidden; use clock enable `ce`).
- **INV-RTL-03 (Exact Hogenauer CIC Bit-Growth):** CIC integrator/comb registers MUST be sized to $W_{\text{cic}} = W_{\text{in}} + \lceil N \log_2(R M) \rceil$ using exact two's-complement modulo wrap-around (NEVER saturate inside CIC integrators). Width reduction at the CIC output MUST apply convergent round-half-to-even (`guard`/`round`/`sticky`) + symmetric saturation.
- **INV-RTL-04 (Validated CDC & RDC):** Every multi-bit clock crossing (`adc_clk` $\leftrightarrow$ `host_bus_clk`) MUST use a Cummings Gray-code asynchronous FIFO (or validated `req`/`ack` handshake). Never pass multi-bit binary buses through 2-FF synchronizers. Reset de-assertion MUST be synchronous per clock domain.
- **INV-RTL-05 (Dedicated Low-Jitter ADC Sampling Clock):** In bandpass sampling at ~45 MHz IF, the ADC sampling clock MUST come from a dedicated crystal oscillator (or ultra-low-jitter clock synthesizer), NEVER from an internal FPGA PLL output.
- **INV-RTL-06 (0-LSB Bit-Exact Verification):** Every RTL DSP module MUST pass `verilator --lint-only -Wall`, Cocotb/Verilator self-checking scoreboards with **0 LSB** difference against a fixed-point golden model, and SymbiYosys formal verification for CDC FIFOs and FSMs.

### 1.4 Real-Time Systems, Concurrency & DMA Invariants
- **INV-RT-01 (Hard-RT Callback Purity):** Real-time DMA ISRs and Core 1 DSP loops MUST perform zero heap allocations, zero blocking mutex acquisitions, zero syscalls/logging I/O, and have statically bounded stack depth.
- **INV-RT-02 (Explicit Memory Ordering & Cache Coherency):** Never confuse `volatile` with atomic synchronization or hardware memory barriers. Lock-free SPSC rings (`bbq2`/`bbqueue`) MUST use `Acquire`/`Release` ordering. Non-coherent DMA buffers MUST be cache-line aligned and padded (64 B on ESP32-P4/RISC-V/ARM64; 32 B on Cortex-M7) with explicit `Clean` before TX and pre/post `Invalidate` around RX (`esp_cache_msync` on ESP-IDF) or placed in non-cacheable SRAM/MPU regions.
- **INV-RT-03 (Empirical Latency $\neq$ Formal WCET):** Cycle counter histograms (`mcycle`, `DWT->CYCCNT`, `perf`) MUST be reported as empirical telemetry, never claimed as formal WCET proofs.

---

## 2. Controlled Axes of Variation (Variants)

Every axis below is an **explicit design decision expected to change** (Parnas, 1972) and is encapsulated behind a dedicated port or target directory:

| Variant Axis | Initial Reference Selection | Supported / Planned Variants | Isolation Mechanism |
| :--- | :--- | :--- | :--- |
| **V1 — RF Front-End** | Reclaimed Can Tuner (`M1967D` SAW + `TDA9800T`, 48–860 MHz) | Direct-conversion I/Q tuner, HF direct-sampling LPF, SoapySDR/Seify virtual front-end | `RfFrontend` trait (`crates/sdr-core`) + `crates/driver-*` |
| **V2 — ADC & Clocking** | `AD9226` (12-bit, 36 MSPS dedicated XO, 3rd Nyquist zone) | `AD9280` (8-bit), `LTC2208` (16-bit), 40 MSPS clock plan, offline `.cs16` file capture | `adc_capture` wrapper in `rtl/targets/*` + `AdcSpec` config |
| **V3 — FPGA Silicon & Board** | **Muse Lab iCESugar-Pro v1.3 + Dock (`Lattice LFE5U-25F-6BG256C`)** | Sipeed Tang Primer 25K (`GW5A-LV25MG121`), AMD/Xilinx Artix-7/Zynq, Intel/Altera Cyclone | `rtl/targets/<board>/` + FuseSoC/Edalize `.core` targets |
| **V4 — FPGA $\leftrightarrow$ Host Link** | SPI Master/Slave (control + low-rate I/Q) & `PARLIO RX` / `I2S` (high-rate I/Q) | QSPI, AXI4-Lite/DMA (Zynq/SoC), Linux `spidev`/IIO/UIO, UDP VITA-49.2 | `rtl/bridges/*` + `IqStreamSource` & `ControlBus` traits |
| **V5 — Compute Platform / OS** | **ESP32-P4 Rev 1.3** (`esp-idf-hal`/`esp-idf-svc`, `REV_LESS_V3=y`) | ESP32-P4 Rev 3.x, STM32 H7/G4/U5 (`embassy-stm32`/RTIC), Orange Pi RV2 (RISC-V), Orange Pi 6 Plus (CIX Sky1), Rockchip RK3588, Host x86-64/ARM64 | `targets/<platform>/` (isolated Cargo manifests) |
| **V6 — DSP Pipeline & Demodulators** | VSB Equalizer FIR + WFM / NFM / AM / SSB + FFT Waterfall | Costas BPSK/QPSK, Gardner timing recovery, Polyphase channelizer, Noise blanker | `SignalStage<In, Out>` trait + `DemodPipeline` enum / FutureSDR adapter |
| **V7 — Arithmetic Precision** | FPGA `Q1.11` $\to$ `Q1.15`; MCU `f32` / `Q1.31` | `f64` / `Double64` on SBC/Host; `Q1.15` fixed-point for FPU-less MCUs | Generic `Sample` types + `rtcore-dsp` |

---

## 3. Mandatory Engineering Gates (G1–G5)

Before any implementation PR is merged in later phases, the PR description MUST include an explicit gate checklist (`PASS` / `FAIL` / `BLOCKED`):

| Gate | DSP (`crates/sdr-dsp`) | RTL (`rtl/core`) | Systems & Drivers (`crates/driver-*`, `targets/*`) | Contracts (`spec/`, `sdr-core`) |
| :--- | :--- | :--- | :--- | :--- |
| **G1** | Mathematical spec ($H(z)$, ROC, $f_s$, normalization) | $H(z)$, $f_s$, $f_{\text{clk}}$, $T_\infty$, $Q_{m.n}$ & bit-growth | Research & reuse audit + license check | Owners & consumers identified |
| **G2** | Numeric format, headroom, overflow/dither policy | Convergent rounding + symmetric saturation (or exact CIC wrap) | Layer topology & 150–400 LOC file budget | Single authoritative schema (`ddc_csr.rdl` / VITA-49) |
| **G3** | Stability ($|z|<1$), conditioning $\kappa(A)$, error budget | Synchronous RTL, registered DSP slices, PPA rationale | Canonical glossary + fallible `no_std` boundaries | Generated types/RTL synchronized; zero hand copies |
| **G4** | Roofline / WCET / `no_alloc` / denormal guard | CDC/RDC proofs + `.lpf`/`.sdc` STA closure (no blind false_path) | Cache-line DMA coherency + `Acquire`/`Release` + unwind | Additive versioning / migration plan verified |
| **G5** | `>128-bit` quantized-input oracle + BMOA `<B,M,O>` | `verilator --lint-only -Wall`, 0-LSB Cocotb, SymbiYosys formal | ASan/UBSan/TSan/Miri (host) + HIL hardware check | Consumer fixtures & provider output pass same contract |
