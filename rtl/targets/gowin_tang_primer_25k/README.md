# FPGA Target Template — Sipeed Tang Primer 25K (Dock) `[WIP]`

* **Status:** Secondary / Portable Template (Gowin GW5A family).
* **Silicon:** Gowin **`GW5A-LV25MG121`** (23,040 LUT4, 56 B-SRAM / 1,008 Kbit, 3× PMOD + 40-pin header, onboard USB-JTAG).
* **Planned Artifacts:** `top_tang_primer_25k.sv`, `tang_primer_25k.cst` (datasheet-verified pinout), `tang_primer_25k.sdc` (clock & CDC constraints), FuseSoC target profile for `nextpnr-himbaechel`/`Apicula` and `Gowin EDA`.
* **Verification Rule:** All `.cst` pin numbers and `IO_TYPE` bank voltages must be verified against the official Sipeed Tang Primer 25K Dock schematic before synthesis.
