# Languages, Specifications, Toolchains, and Crate Ecosystem Reference

> **Status:** `[WIP, Work In Progress]` — Authoritative Engineering Stack

This document specifies every language standard, compiler/EDA toolchain, Rust crate, and verification framework used across OpenStrata so that there are zero undocumented tool dependencies or version ambiguities.

---

## 1. Programming & Hardware Description Languages

| Language | Standard / Profile | Role in OpenStrata | Mandatory Rules & Official Reference |
| :--- | :--- | :--- | :--- |
| **Rust** | Edition 2024 (MSRV $\ge$ 1.93; `core::error::Error` in `no_std`) | Layers 0–4: `sdr-core`, `sdr-dsp`, portable drivers (`embedded-hal` 1.0), ESP32-P4 ESP-IDF adapter, STM32 & Linux SBC adapters | `#![no_std]` and `#![forbid(unsafe_code)]` in Layers 0–3; `unsafe` confined strictly to Layer 4 DMA/MMIO adapters and verified under Miri/audit. Ref: *The Rust Reference* & *Rust API Guidelines* (`https://rust-lang.github.io/api-guidelines/`). |
| **SystemVerilog** | **IEEE Std 1800-2017 / 1800-2023** (strict vendor-neutral synthesizable subset) | `rtl/targets/` silicon shells, `rtl/bridges/`, `rtl/core/` CDC FIFOs / structural top / PeakRDL CSR wiring, `sim/formal/` SVA proofs | `logic`, `always_ff @(posedge clk)` (`<=`), `always_comb` (`=` with top defaults), `localparam`. Zero vendor primitives in `rtl/core/`. Optional `sv2v` lowering when targeting legacy Verilog-only tools. |
| **Amaranth HDL** | **Amaranth (Python 3.11+, `BSD-2-Clause`)** (`amaranth.lib.wiring`) | `rtl/core/` math-driven parameterized DSP datapaths (Hogenauer CIC, compensation/Half-Band/IFIR/FRM FIRs, Farrow ASRC, CORDIC, rounding/saturation, ROMs) (`ADR-0007`) | Zero vendor primitives; consume pre-quantized integer manifests from `sim/oracles/` (no implicit re-quantization); emit direct Yosys RTLIL and portable Verilog; audit post-synthesis DSP/BRAM packing. Ref: `https://amaranth-lang.org/`. |
| **SystemRDL** | **Accellera SystemRDL 2.0** | `spec/ddc_csr.rdl` (Single Source of Truth for FPGA CSR registers) | Compiled via `PeakRDL-regblock` to SystemVerilog and exported to Rust register types. Ref: `https://www.accellera.org/downloads/standards/systemrdl`. |
| **Python 3.11+** | Offline Verification, Co-Simulation & Amaranth RTL Generation | `sim/cocotb/` testbenches, `sim/oracles/` (`mpmath` `mp.dps >= 50`), convex/Remez/Farrow/spectral-factorization coefficient synthesis (`NumPy`/`SciPy`/`CVXPY`), `rtl/core/` Amaranth DSP generators | Never part of runtime embedded/FPGA execution. Deterministic seeded generators, hashed quantized manifests + `0 LSB` scoreboards. |
| **Julia 1.10+ (Optional)** | High-Precision Offline Oracle & FIR/Multirate Compiler (`SalatielBM22/ScientificFIRCompiler`, `MPL-2.0`/`Apache-2.0`) | `sim/oracles/` (`BigFloat` $\ge$ 256-bit), Filip Remez, Clarabel convex autocorrelation + Olivier–Barnard PD Cholesky + Orchard–Willson minimum-phase factorization, HiGHS sparse/FWL MILP, Vaidyanathan–Nguyen Half-Band, Hogenauer CIC + inverse-sinc compensation, Vesma–Saramäki Modified/Transposed Farrow ASRC | Exports deterministic pre-quantized `Q_{m.n}` manifests conforming to `spec/dsp-coeff-manifest.schema.json` (v0.1.0) with Julia/Python byte-identical `payloadSha256` + `tapsBinarySha256` verified by Amaranth generators. Ref: `https://github.com/SalatielBM22/ScientificFIRCompiler`. |

---

## 2. Rust Crate Ecosystem (All Permissively Licensed `Apache-2.0`/`MIT`/`MPL-2.0` Compatible)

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

### 2.4 Reusable Safe DSP Building Blocks (Permissive / `MPL-2.0` Clean-Room Audit Required)
Where license-compatible (`Apache-2.0`/`MIT`/`MPL-2.0`, verified before adding to `Cargo.toml`), OpenStrata's Layer 2 (`sdr-dsp`) is designed to reuse safe, `#![no_std]`, `#![forbid(unsafe_code)]`, allocation-free Rust DSP primitives from the maintainer's ecosystem:
* `SM-Acoustics/rtcore-dsp` — Fixed-point `Q1.15`/`Q1.31`, `Double64`, TPDF dither, SIMD primitives.
* `SM-Acoustics/rtwin` — Spectral windows (Blackman-Harris, Kaiser, Flat-Top) + ENBW/CG/COLA metrology.
* `SalatielBM22/TimeLessFFT` / `SM-Acoustics/rtfft-rs` — Allocation-free multi-ISA SIMD FFT/RFFT for waterfall PSD, PBFDAF, and fast convolution.
* `SM-Acoustics/rtconv-simd` — Partitioned FIR/convolution for VSB SAW equalization and adaptive frequency-domain blocks.
* `SalatielBM22/ScientificFIRCompiler` (`MPL-2.0` + `Apache-2.0`) — Offline Julia `>128-bit` FIR/phase/CIC-compensation/Half-Band/Farrow ASRC compiler emitting contract-verified `spec/dsp-coeff-manifest.schema.json` (v0.1.0) manifests for Amaranth HDL (`rtl/core/`) and fixed-point `sdr-dsp` stages (`https://github.com/SalatielBM22/ScientificFIRCompiler`).

---

## 3. FPGA, Simulation, Formal & Contract Toolchains

| Category | Tool | Purpose & Target Coverage | Official Reference |
| :--- | :--- | :--- | :--- |
| **Parameterized DSP RTL Generation** | **Amaranth HDL** (`amaranth` + `amaranth.lib.wiring`) | Generates math-driven DSP datapaths (`rtl/core/`), emits native Yosys RTLIL & portable Verilog, and runs fast Python unit simulation alongside `mpmath` oracles (`ADR-0007`) | `https://amaranth-lang.org/` |
| **Build Orchestration** | **FuseSoC + Edalize** | Single `.core` manifest driving sim, formal, and multi-vendor P&R | `https://fusesoc.readthedocs.io/` |
| **CSR Generation** | **PeakRDL + `PeakRDL-regblock`** | Compiles `spec/ddc_csr.rdl` (SystemRDL 2.0) $\to$ SystemVerilog CSR + Rust docs/maps | `https://peakrdl.readthedocs.io/` |
| **Lint & Fast Sim** | **Verilator** (`--lint-only -Wall --trace-fst`) | Static RTL lint + cycle-accurate C++/Python co-simulation | `https://verilator.org/` |
| **Co-Simulation** | **Cocotb** | Python async testbenches comparing RTL outputs bit-for-bit (`0 LSB`) vs. golden models | `https://docs.cocotb.org/` |
| **Formal Verification** | **SymbiYosys (`sby`) + Z3 / Bitwuzla** | SVA Bounded Model Checking (BMC), k-induction, and `equiv_*` proofs (especially Gray async FIFO & AXI4-S handshakes) | `https://symbiyosys.readthedocs.io/` |
| **Open-Source ECP5 Flow (Primary)** | **OSS CAD Suite**: `Yosys` + `nextpnr-ecp5` + `Project Trellis` (`ecppack`) + `openFPGALoader` | 100% open-source synthesis, P&R, STA, and flashing for **iCESugar-Pro v1.3 (`LFE5U-25F`)** | `https://github.com/YosysHQ/oss-cad-suite-build` |
| **Open-Source Artix-7 Flow (Muse Lab i9+)** | **`openXC7`**: `Yosys` (`synth_xilinx`) + `nextpnr-xilinx` + `prjxray` + `fasm2frames` / `fpga-as` + `openFPGALoader` (`ch347_jtag`) | 100% open-source synthesis and bitstream generation for **Colorlight i9+ v6.1 (`XC7A50T-1FGG484`)** without Vivado | `https://github.com/openXC7` |
| **Vendor Artix-7 / Zynq Flow** | **AMD Vivado** (`vivado -mode batch` via Edalize) | Full vendor STA closure, `DSP48E1` pre-adder utilization inspection, and Zynq PS-PL integration (`XC7A50T` / 7-Series) | AMD Vivado Design Suite Docs |
| **Gowin Flow (Template)** | `Yosys` + `nextpnr-himbaechel` + `Apicula` (or **Gowin EDA** for full STA/hard IP) | Synthesis & flashing for **Sipeed Tang Primer 25K (`GW5A-25`)** | `https://github.com/YosysHQ/apicula` |
| **Altera/Intel Flow (Template)** | **Intel Quartus Prime** (via Edalize) | Synthesis & STA for Cyclone V / 10 templates | Intel FPGA Documentation |
| **Software Verification** | `cargo clippy`, `cargo +nightly miri test`, ASan/UBSan/TSan, `cargo-call-stack` | Static lint, Stacked/Tree Borrows aliasing soundness, UB/race detection, static stack depth | Rust & LLVM Sanitizers docs |
