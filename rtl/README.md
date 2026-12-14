# `rtl/` — Multi-Vendor Synthesizable SystemVerilog Gateware `[WIP]`

## Layering Invariant
* **`rtl/core/`** — 100% vendor-neutral SystemVerilog (IEEE 1800-2017 subset) interconnected exclusively via **AXI4-Stream** (`IHI 0051B`). Zero vendor primitives allowed.
* **`rtl/bridges/`** — Host-control-to-CSR bus adapters (`spi_to_csr`, `axil_to_csr`).
* **`rtl/targets/`** — Thin board/vendor wrappers isolating clocks, reset synchronizers, I/O standards, and verified pinout/STA constraints:
  * `lattice_icesugar_pro_v1_3_dock/` — Primary target: **Muse Lab iCESugar-Pro v1.3 + Dock (`Lattice LFE5U-25F-6BG256C`)**.
  * `xilinx_colorlight_i9plus_xc7a50t/` — High-headroom Muse Lab target: **Colorlight i9+ v6.1 + Ext-Board (`AMD/Xilinx Artix-7 XC7A50T-1FGG484`)**.
  * `gowin_tang_primer_25k/` — Template: **Sipeed Tang Primer 25K (`Gowin GW5A-LV25MG121`)**.
  * `xilinx_7series/` — Generic template: **AMD/Xilinx Artix-7 / Zynq-7000**.
  * `altera_cyclone/` — Generic template: **Intel/Altera Cyclone V / 10**.
* **Planned Root Manifest:** `ddc_core.core` (FuseSoC / Edalize manifest driving Verilator, Cocotb, SymbiYosys, Yosys/nextpnr-ecp5, openXC7/nextpnr-xilinx, Yosys/nextpnr-himbaechel, Gowin EDA, Vivado, and Quartus).
