# Languages, Specifications, Toolchains, and Crate Ecosystem Reference

> **Status:** `[WIP, Work In Progress]` — Authoritative Engineering Stack

This document specifies every language standard, compiler/EDA toolchain, Rust crate, and offline synthesis/verification framework used across OpenStrata so that there are zero undocumented tool dependencies or version ambiguities.

---

## 1. Programming & Hardware Description Languages

| Language | Standard / Profile | Role in OpenStrata | Mandatory Rules & Official Reference |
| :--- | :--- | :--- | :--- |
| **Rust** | Edition 2024 (MSRV $\ge$ 1.85; `core::error::Error` in `no_std`) | Layers 0–4: `sdr-core`, `sdr-dsp`, portable drivers (`embedded-hal` 1.0), ESP32-P4 ESP-IDF adapter, STM32 & Linux SBC adapters | `#![no_std]` and `#![forbid(unsafe_code)]` in Layers 0–3; `unsafe` confined strictly to Layer 4 DMA/MMIO adapters and verified under Miri/audit. Ref: *The Rust Reference* & *Rust API Guidelines* (`https://rust-lang.github.io/api-guidelines/`). |
| **SystemVerilog** | **IEEE Std 1800-2017 / 1800-2023** (strict vendor-neutral synthesizable subset) | `rtl/core/` (AXI4-S DDC/Farrow/FRM/QR-RLS pipelines), `rtl/bridges/`, `rtl/targets/` shells | `logic`, `always_ff @(posedge clk)` (`<=`), `always_comb` (`=` with top defaults), `localparam`. Zero vendor primitives in `rtl/core/`. Optional `sv2v` lowering when targeting legacy Verilog-only tools. |
| **SystemRDL** | **Accellera SystemRDL 2.0** | `spec/ddc_csr.rdl` (Single Source of Truth for FPGA CSR registers) | Compiled via `PeakRDL-regblock` to SystemVerilog and exported to Rust register types. Ref: `https://www.accellera.org/downloads/standards/systemrdl`. |
| **Python 3.11+** | Offline Synthesis, Verification & Co-Simulation Only | `sim/cocotb/` testbenches, `sim/oracles/` (`mpmath` `mp.dps >= 50`), convex/minimax FIR & Farrow design (`SciPy`, `CVXPY`/`Clarabel`, `FINUFFT`), BMOA audits | Never part of runtime embedded/FPGA execution. Deterministic seeded generators + `0 LSB` scoreboards. |
| **Julia 1.10+ (Optional)** | High-Precision Offline Oracle & Convex/Minimax FIR Synthesis | `sim/oracles/` (`BigFloat` $\ge$ 256-bit), Filip (2016) Remez, Olivier–Barnard PD Cholesky + Orchard–Willson spectral factorization, FWL/Pareto optimization | Optional complementary numerical oracle for `>128-bit` cross-checks and ABNT NBR 5891 reporting. |

---

## 2. Rust Crate Ecosystem (All Permissively Licensed `MIT OR Apache-2.0` Compatible)

### 2.1 Hardware Abstraction & Driver Layer
* **`embedded-hal` (1.0.x)** & **`embedded-hal-async` (1.0.x)** — Platform-agnostic blocking/async traits (`I2c`, `SpiDevice`, `Pwm`, `DelayNs`). Verified via Context7 (`/rust-embedded/embedded-hal`).
* **`embedded-hal-bus`** — Safe SPI/I2C bus sharing (`RefCellDevice`, `CriticalSectionDevice`, `MutexDevice`).
* **`embedded-hal-mock`** — Deterministic host-side transaction mocking for Layer 3 driver CI tests.
* **`linux-embedded-hal` (0.4.x)** — Implements `embedded-hal` 1.0 over Linux `/dev/i2c-*` (`I2cdev`), `/dev/spidev*` (`SpidevDevice`), and `gpiod` for Orange Pi RV2, Orange Pi 6 Plus, and Rockchip SBCs. Verified via Context7 (`/rust-embedded/linux-embedded-hal`).
* **`device-driver`** — Declarative, type-safe `no_std` register driver generation for I2C/SPI/CSR devices.

### 2.2 ESP32-P4 Rev 1.3 Platform Adapter (`targets/esp32p4-idf` Only)
* **`esp-rs/esp-idf` monorepo** (`esp-idf-svc`, `esp-idf-hal`, `esp-idf-sys`) — Target `riscv32imafc-esp-espidf` against ESP-IDF v5.5.x / v6.x (`CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y`). Note: `esp-idf-svc` re-exports `esp-idf-hal` and `esp-idf-sys`. Ref: `https://github.com/esp-rs/esp-idf`.

### 2.3 Zero-Copy Real-Time Memory, Wire Protocols & SDR Runtimes
* **`bbq2` / `bbqueue`** — Lock-free SPSC BipBuffer (`no_std`, `Acquire`/`Release`) granting contiguous DMA slices without byte-wise copying.
* **`rtrb`** — Lock-free SPSC ring buffer for Linux SBC `std` real-time threads.
* **`heapless`** — Fixed-capacity `no_std` static collections.
* **`vita49` (2.x)** — ANSI/VITA 49.2-2017 VRT packet framing (I/Q data + RF/sample-rate context metadata).
* **`postcard`** — Deterministic `no_std` binary serialization (`serde`) for the control plane.
* **`FutureSDR`** (`https://github.com/FutureSDR/FutureSDR`, optional in `targets/linux-sbc`) — Async Rust SDR runtime for heterogeneous multi-core/FPGA execution (Volz, Koch & Bloessl, 2023).
* **`seify` / `soapysdr`** (optional in `targets/host-sim` & `targets/linux-sbc`) — External SDR hardware validation harness.

### 2.4 Reusable Safe DSP Building Blocks (Permissive Clean-Room Audit Required)
Where dual-licensed `MIT OR Apache-2.0` (verified before adding to `Cargo.toml`), OpenStrata's Layer 2 (`sdr-dsp`) is designed to reuse safe, `#![no_std]`, `#![forbid(unsafe_code)]`, allocation-free Rust DSP primitives from the maintainer's ecosystem:
* `SM-Acoustics/rtcore-dsp` — Fixed-point `Q1.15`/`Q1.31`, `Double64`, TPDF dither, SIMD primitives.
* `SM-Acoustics/rtwin` — Spectral windows (Blackman-Harris, Kaiser, Flat-Top) + ENBW/CG/COLA metrology.
* `SalatielBM22/TimeLessFFT` / `SM-Acoustics/rtfft-rs` — Allocation-free multi-ISA SIMD FFT/RFFT for WOLA STFT, PBFDAF/MDF, and waterfall PSD.
* `SM-Acoustics/rtconv-simd` — Partitioned FIR/convolution for VSB SAW equalization.

---

## 3. FPGA, Simulation, Formal & Offline DSP Toolchains

| Category | Tool | Purpose & Target Coverage | Official Reference |
| :--- | :--- | :--- | :--- |
| **Build Orchestration** | **FuseSoC + Edalize** | Single `.core` manifest driving sim, formal, and multi-vendor P&R | `https://fusesoc.readthedocs.io/` |
| **CSR Generation** | **PeakRDL + `PeakRDL-regblock`** | Compiles `spec/ddc_csr.rdl` (SystemRDL 2.0) $\to$ SystemVerilog CSR + Rust docs/maps | `https://peakrdl.readthedocs.io/` |
| **Lint & Fast Sim** | **Verilator** (`--lint-only -Wall --trace-fst`) | Static RTL lint + cycle-accurate C++/Python co-simulation | `https://verilator.org/` |
| **Co-Simulation** | **Cocotb** | Python async testbenches comparing RTL outputs bit-for-bit (`0 LSB`) vs. golden models | `https://docs.cocotb.org/` |
| **Formal Verification** | **SymbiYosys (`sby`) + Z3 / Bitwuzla** | SVA Bounded Model Checking (BMC), k-induction, and `equiv_*` proofs (Gray async FIFO & AXI4-S handshakes) | `https://symbiyosys.readthedocs.io/` |
| **Open-Source ECP5 Flow (Primary A)** | **OSS CAD Suite**: `Yosys` + `nextpnr-ecp5` + `Project Trellis` (`ecppack`) + `openFPGALoader` | 100% open-source synthesis, P&R, STA, and flashing for **iCESugar-Pro v1.3 (`LFE5U-25F`)** | `https://github.com/YosysHQ/oss-cad-suite-build` |
| **Open-Source 7-Series Flow (Co-Primary B)** | **`openXC7`**: `Yosys` + `openXC7/nextpnr` (`nextpnr-xilinx`) + `prjxray` / `prjxray-db` + `OpenOCD` / `openFPGALoader` | Open-source synthesis, P&R, and flashing for **Muse Lab Colorlight i9+ v6.1 (`XC7A50T-FGG484`)** | `https://github.com/orgs/openXC7/repositories` |
| **Vendor Sign-Off Flows** | **AMD Vivado** / **Gowin EDA** / **Intel Quartus Prime** | Full worst-case STA closure (`.xdc`/`.sdc`), RGMII 1 GbE timing on `XC7A50T`, and Tang Primer 25K / Cyclone templates | Vendor portals |
| **Gowin Open Flow (Template)** | `Yosys` + `nextpnr-himbaechel` + `Apicula` | Open-source flow for **Sipeed Tang Primer 25K (`GW5A-25`)** | `https://github.com/YosysHQ/apicula` |
| **Offline DSP Synthesis** | `pm-remez` (Filip 2016), `CVXPY` + `Clarabel`/`SCS` (LP/SOCP/SDP), `mpmath`, `FINUFFT` | Offline minimax/convex FIR, Farrow ASRC, spectral factorization, and `>128-bit` oracles | SciPy / CVXPY / Flatiron FINUFFT docs |
| **Software Verification** | `cargo clippy`, `cargo +nightly miri test`, ASan/UBSan/TSan, `cargo-call-stack` | Static lint, Stacked/Tree Borrows aliasing soundness, UB/race detection, static stack depth | Rust & LLVM Sanitizers docs |
