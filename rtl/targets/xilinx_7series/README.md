# FPGA Target Template — Generic AMD/Xilinx 7-Series & Zynq-7000 `[WIP]`

* **Status:** Generic Portable Vendor Template (see [`../xilinx_colorlight_i9plus_xc7a50t/`](../xilinx_colorlight_i9plus_xc7a50t/README.md) for the concrete Muse Lab **Colorlight i9+ v6.1 `XC7A50T-FGG484`** board target).
* **Silicon Scope:** Generic Artix-7 (`XC7A35T`/`XC7A100T`), Kintex-7, and Zynq-7000 (`XC7Z010`/`XC7Z020` PS-PL AXI4-Lite/AXI-DMA).
* **Planned Artifacts:** `top_xilinx_7series.sv`, `constraints.xdc`, FuseSoC/Edalize Vivado & `openXC7` targets using `axil_to_csr.sv` (Zynq PS-PL) or `spi_to_csr.sv` (standalone Artix-7).
