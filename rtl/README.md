# `rtl/` — Multi-Vendor Synthesizable Gateware (SystemVerilog + Amaranth) `[WIP]`

* **License:** `CERN-OHL-W-2.0` (CERN Open Hardware Licence Version 2 — Weakly Reciprocal; see `LICENSING.md` / `REUSE.toml`).
* **Architectural Decision:** Governed by [`ADR-0003`](../docs/adr/0003-fpga-axi4s-systemrdl-fusesoc-portability.md) and [`ADR-0007`](../docs/adr/0007-hybrid-amaranth-systemverilog-gateware.md).

## Layering Invariant (Hybrid SystemVerilog + Amaranth Split)
* **`rtl/core/`** — 100% vendor-neutral gateware interconnected exclusively via **AXI4-Stream** (`IHI 0051B`). Zero vendor primitives allowed.
  * **Amaranth HDL (Python, `amaranth.lib.wiring`):** Math-driven parameterized DSP datapaths (Hogenauer CIC, compensation/Half-Band/IFIR/FRM FIRs, Modified/Transposed Farrow ASRC, CORDIC, convergent *round-half-to-even* + symmetric saturation, and ROMs consuming pre-quantized `Q_{m.n}` manifests from `sim/oracles/`). Emits native Yosys RTLIL (OSS CAD Suite) and portable Verilog (Verilator/Vivado/Quartus).
  * **SystemVerilog (IEEE 1800-2017 subset):** Structural top-level composition (`ddc_core_top.sv`), PeakRDL CSR wiring, Cummings Gray-code CDC Async FIFO (`cdc_gray_async_fifo.sv`), and SVA formal boundaries.
* **`rtl/bridges/`** — Pure SystemVerilog host-control-to-CSR bus adapters (`spi_to_csr`, `axil_to_csr`).
* **`rtl/targets/`** — Pure SystemVerilog thin board/vendor shells isolating clocks, reset synchronizers, I/O standards, explicit DSP/BRAM primitive wrappers when required, and verified pinout/STA constraints.
* **Post-Synthesis Audit:** Every Amaranth-generated DSP block MUST pass synthesis utilization checks confirming registered DSP slice (`MULT18X18D`/`ALU54B`, `DSP48E1`, `MULT18X18`/`ALU54D`) and Block RAM inference with zero unintended LUT spillover.
* **Planned Root Manifest:** `ddc_core.core` (FuseSoC / Edalize manifest driving Verilator, Cocotb, SymbiYosys, Yosys/nextpnr-ecp5, openXC7/nextpnr-xilinx, Yosys/nextpnr-himbaechel, Gowin EDA, Vivado, and Quartus).
