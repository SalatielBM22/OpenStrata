# `rtl/` — Multi-Vendor Synthesizable SystemVerilog Gateware `[WIP]`

* **License:** `CERN-OHL-W-2.0` (CERN Open Hardware Licence Version 2 — Weakly Reciprocal; see `LICENSING.md` / `REUSE.toml`).

## Layering Invariant
* **`rtl/core/`** — 100% vendor-neutral SystemVerilog (IEEE 1800-2017 subset) interconnected exclusively via **AXI4-Stream** (`IHI 0051B`). Zero vendor primitives allowed.
* **`rtl/bridges/`** — Host-control-to-CSR bus adapters (`spi_to_csr`, `axil_to_csr`).
* **`rtl/targets/`** — Thin board/vendor wrappers isolating clocks, reset synchronizers, I/O standards, and verified pinout/STA constraints.
* **Planned Root Manifest:** `ddc_core.core` (FuseSoC / Edalize manifest driving Verilator, Cocotb, SymbiYosys, Yosys/nextpnr-ecp5, Yosys/nextpnr-himbaechel, Gowin EDA, Vivado, and Quartus).
