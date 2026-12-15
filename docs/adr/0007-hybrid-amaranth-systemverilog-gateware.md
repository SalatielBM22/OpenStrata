# ADR-0007: Hybrid Amaranth + SystemVerilog Gateware Strategy for Parameterized DSP Datapaths

* **Status:** Accepted
* **Date:** 2026-12-15
* **Deciders:** SalatielBM22 (OpenStrata)
* **References:** Amaranth HDL (`https://amaranth-lang.org/`, `amaranth.lib.wiring`, `BSD-2-Clause`); Parhi (*VLSI Digital Signal Processing Systems*, 1999); Hogenauer (*IEEE TASSP*, 1981); Cummings (*SNUG 2002 / 2008*); `ADR-0003`; `ADR-0005`; `docs/references/languages-and-toolchains.md`.

## Context

OpenStrata targets portable multi-vendor FPGA gateware across Lattice ECP5 (`LFE5U-25F`, `iCESugar-Pro v1.3`), AMD/Xilinx Artix-7 (`XC7A50T`, `Colorlight i9+ v6.1`), Gowin (`GW5A-25`, `Tang Primer 25K`), and Intel/Altera Cyclone templates while enforcing strict numerical metrology (`0 LSB` RTL vs. fixed-point models audited against `>128-bit` quantized-input oracles in Python `mpmath` and Julia `BigFloat`).

Hand-authoring deeply parameterized DSP datapaths in raw SystemVerilog (exact Hogenauer CIC register widths, $L_1$-norm accumulator bit-growth, Parhi-folded MAC schedules, Modified/Transposed Farrow subfilters, IFIR/FRM/Half-Band cascades, and quantized coefficient ROMs) creates a fragile manual boundary between offline mathematical synthesis scripts and RTL.

Three modern HDL alternatives were evaluated alongside IEEE 1800 SystemVerilog:
1. **Amaranth HDL (Python, `BSD-2-Clause`):** Turing-complete Python hardware generator emitting native Yosys RTLIL and portable Verilog, with typed component interfaces (`amaranth.lib.wiring`), native Python simulation alongside `mpmath`/`NumPy`/`SciPy`, and mature OSS CAD Suite / SymbiYosys integration.
2. **Spade:** Rust-inspired standalone HDL (`swim` toolchain) with compile-time `pipeline(N)` cycle alignment, but lacking Turing-complete offline filter/math synthesis integration with Python/Julia oracles and still requiring manual STA/DSP-packing closure in backend tools.
3. **RHDL (Rust):** Compiles safe Rust subsets to Verilog, but remains experimental for strict multi-vendor STA closure, formal verification, and deterministic DSP slice packing.

## Decision

Adopt a **two-tier hybrid gateware architecture** combining **Amaranth HDL** for math-driven parameterized DSP datapaths with **hand-authored IEEE 1800 SystemVerilog** for fixed silicon shells, CDC/RDC boundaries, CSR integration, and formal verification:

1. **Amaranth HDL (`rtl/core/`, `CERN-OHL-W-2.0`) for Parameterized DSP Datapaths:**
   * Author math-driven, heavily parameterized vendor-neutral DSP generators in **Amaranth (Python 3.11+)** using **`amaranth.lib.wiring`** (`Signature`, `Component`) to enforce clean, small, audit-friendly module boundaries (150–400 LOC target per generator).
   * Scope covers exact-width Hogenauer CIC decimators, inverse-sinc / Half-Band / IFIR / FRM / sparse compensation FIRs, Modified/Transposed Farrow ASRC blocks, pipelined circular CORDIC (`1/K_n`), standardized convergent *round-half-to-even* (`guard`/`round`/`sticky`) + symmetric saturation stages, and coefficient ROMs.
   * Consume **deterministic pre-quantized coefficient manifests** (JSON/TOML containing exact $Q_{m.n}$ integer taps, $L_1$-norm accumulator width proof, Parhi folding validity $D_F(U \to V) \ge 0$, nominal gain, and SHA-256 hash) exported by `sim/oracles/` (Python `mpmath` / Julia `BigFloat`). Amaranth generators MUST NOT silently re-quantize floating-point coefficients.
2. **Pure Hand-Authored SystemVerilog (`IEEE 1800-2017/2023`) for Fixed Shells, Bridges & Critical Boundaries:**
   * Keep **`rtl/targets/<board>/`** (PLLs/MMCMs, external ADC clock inputs, DDR I/O, explicit vendor DSP/BRAM primitive wrappers when required, pin/STA constraints `.lpf`/`.xdc`/`.cst`/`.sdc`/`.qsf`), **`rtl/bridges/`** (`spi_to_csr.sv`, `axil_to_csr.sv`), **`PeakRDL-regblock`** CSR wiring (`spec/ddc_csr.rdl`), **`cdc_gray_async_fifo.sv`** (Cummings Gray Async FIFO + `ASYNC_REG` synchronizers + RDC isolation), and **SVA / SymbiYosys** formal harnesses (`sim/formal/`) strictly in hand-authored SystemVerilog.
3. **Dual Portable Emission & Mandatory Post-Synthesis Audits:**
   * Emit native **Yosys RTLIL** directly into **OSS CAD Suite** (`nextpnr-ecp5`, `nextpnr-himbaechel`, `openXC7`) and clean vendor-neutral **Verilog** for **FuseSoC/Edalize**, **Verilator/Cocotb**, **AMD Vivado**, **Gowin EDA**, and **Intel Quartus**.
   * Every Amaranth-generated DSP module MUST pass: (a) native Python/Amaranth + Verilator/Cocotb `0 LSB` bit-exact verification against the fixed-point golden model and `>128-bit` oracle, and (b) post-synthesis resource inspection confirming multipliers and delay lines pack into registered target DSP slices (`MULT18X18D`/`ALU54B`, `DSP48E1`, `MULT18X18`/`ALU54D`) and Block RAMs (`DP16KD`, `RAMB36E1`/`RAMB18E1`, `BSRAM`) rather than leaking into fabric LUTs.
4. **Deferral of Spade and RHDL:**
   * Neither Spade nor RHDL is added to the core OpenStrata toolchain, keeping the active engineering stack consolidated around Rust (`no_std`), SystemVerilog, Amaranth (Python), SystemRDL, and optional Julia oracles.

## Consequences

* **Positive:** Eliminates manual width/scaling/ROM synchronization bugs between Python/Julia mathematical synthesis and FPGA RTL; aligns natively with Yosys/OSS CAD Suite and existing Python `mpmath`/Cocotb verification infrastructure; keeps silicon-critical CDC, STA, and formal boundaries transparent in SystemVerilog.
* **Negative:** Generated Verilog is less readable than handwritten SystemVerilog during deep STA critical-path debugging, and careless async-reset or bit-width expressions in generators can silently defeat vendor DSP/BRAM inference.
* **Mitigation:** Enforce explicit `amaranth.lib.wiring` module hierarchy, synchronous-reset discipline on DSP/BRAM fabric paths, deterministic artifact hashing, and automated post-synthesis utilization checks in CI.
