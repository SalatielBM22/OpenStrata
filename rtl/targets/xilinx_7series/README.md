# FPGA Target Template — Generic AMD/Xilinx 7-Series & Zynq-7000 `[WIP]`

* **Status:** Generic Portable Vendor Template.
* **Concrete Artix-7 Muse Lab Target:** For the **Muse Lab Colorlight i9+ v6.1 (`XC7A50T-1FGG484`) + Ext-Board**, see the dedicated target dossier at [`../xilinx_colorlight_i9plus_xc7a50t/README.md`](../xilinx_colorlight_i9plus_xc7a50t/README.md).
* **Silicon Scope:** Generic Artix-7 (`XC7A35T`/`XC7A100T`), Kintex-7, and Zynq-7000 (`XC7Z010`/`XC7Z020`).
* **Planned Artifacts:** `top_xilinx_7series.sv`, `constraints.xdc`, FuseSoC/Edalize Vivado & `openXC7` profiles using `axil_to_csr.sv` (Zynq PS-PL) or `spi_to_csr.sv` (standalone Artix-7).
