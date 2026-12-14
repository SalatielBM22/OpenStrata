# ADR-0003: Multi-Vendor FPGA Portability via AXI4-Stream, SystemRDL 2.0, and FuseSoC

* **Status:** Accepted
* **Date:** 2026-12-13
* **Deciders:** SalatielBM22 (OpenStrata)

## Context

The initial hardware target for OpenStrata's FPGA DDC is the **Muse Lab iCESugar-Pro v1.3 + Dock** (`Lattice ECP5 LFE5U-25F-6BG256C`), chosen for its mature 100% open-source synthesis stack (`Yosys` + `nextpnr-ecp5` + `Project Trellis`), integrated iCELink debugger, 28 sysDSP slices, and 32 MB SDRAM. However, OpenStrata must also target **Sipeed Tang Primer 25K** (`Gowin GW5A-LV25MG121`), **AMD/Xilinx 7-Series/Zynq**, and **Intel/Altera Cyclone V/10** without rewriting DSP gateware or manually synchronizing register maps across vendors.

## Decision

1. **Synthesizable SystemVerilog Core (`rtl/core/`):** Restrict all DSP modules to a clean, vendor-neutral IEEE 1800-2017 synthesizable subset (`logic`, `always_ff`, `always_comb`, `localparam`) using standard inference templates for registered DSP multipliers and BRAMs. Prohibit vendor primitives inside `rtl/core/`.
2. **AXI4-Stream Interconnect:** Standardize all intra-FPGA DSP datapaths on **ARM AMBA AXI4-Stream** (`IHI 0051B`) so stages (NCO, CIC, FIR, channelizers, FIFOs) are plug-and-play across custom RTL and vendor/LiteX IPs.
3. **SystemRDL 2.0 + PeakRDL Single Source of Truth:** Author the DDC Control & Status Register map once in `spec/ddc_csr.rdl` and generate both the SystemVerilog CSR block (`PeakRDL-regblock`) and Rust driver definitions.
4. **FuseSoC + Edalize Multi-Tool Orchestration:** Describe RTL dependency graphs in `.core` manifests to switch seamlessly between Verilator, Cocotb, SymbiYosys, Yosys/nextpnr-ecp5, Yosys/nextpnr-himbaechel, Gowin EDA, Vivado, and Quartus.
5. **Thin Board Shells (`rtl/targets/<board>/`):** Isolate board-specific clock buffers, PLLs (only for non-ADC system clocks), reset synchronizers, I/O standards, and verified pinout constraint files (`.lpf`, `.cst`/`.sdc`, `.xdc`, `.qsf`).

## Consequences

* **Positive:** Adding a new FPGA board requires only a thin target shell and verified pinout/timing constraints; the verified DDC core and Cocotb/formal testbenches remain 100% unchanged.
* **Negative:** Vendor-specific micro-optimizations (e.g., hard DSP cascade chains) cannot be instantiated directly inside `rtl/core/`.
* **Mitigation:** Rely on portable registered-pipeline inference templates first; if a target later requires a vendor hard-macro override, provide it behind an identical module interface selected by FuseSoC file-set flags.
