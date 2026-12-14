# Primary FPGA Target — Muse Lab iCESugar-Pro v1.3 + Dock (ExtBoard) `[WIP]`

* **Status:** Primary initial hardware target (configuration skeleton — no RTL code committed yet).
* **Silicon:** Lattice ECP5 **`LFE5U-25F-6BG256C`** (CABGA256, 24k LUT4, 56 EBR / 1,008 Kbit BRAM, 28 sysDSP 18×18).
* **Carrier:** 200-pin SODIMM mated into the **iCESugar-Pro ExtBoard / Dock** (not standalone SODIMM).
* **Toolchain:** 100% Open-Source (`Yosys` + `nextpnr-ecp5` + `Project Trellis` `ecppack` + `openFPGALoader` via onboard `iCELink` CMSIS-DAP).

## Verified Core Module Constraints (from `wuxx/icesugar-pro`)
* `clk25_i`: Site **`P6`**, `LVCMOS33`, `25 MHZ` (system/control clock only — do **not** clock the undersampling ADC from `EHXPLLL`).
* `icelink_uart_tx_o` / `icelink_uart_rx_i`: Sites **`B9`** / **`A9`**, `LVCMOS33`.
* `led_r_o` / `led_g_o` / `led_b_o`: Sites **`A11`** / **`B11`** / **`A12`**, `LVCMOS33`.

## Pending Physical Dock Pinout Verification (Mandatory Before Flashing)
Before authoring `icesugar_pro_v1_3_dock.lpf` and `top_icesugar_pro_v1_3_dock.sv`:
1. Confirm exact Dock PMOD/header sites against `wuxx/icesugar-pro` `schematic/iCESugar-Pro-v1.3.pdf` and `doc/eDM-200P.pdf`.
2. Assign external low-jitter `adc_clk_i` (36/40 MHz XO) strictly to a dedicated ECP5 primary clock pin (`PCLK`, verified in `doc/LFE5U-25F-5BG256-Pinout.csv`).
3. Verify all `AD9226` data pins (`D0..D11`, `OTR`) and host link pins (SPI CSR + SPI/I2S/PARLIO IQ) operate at **3.3 V (`LVCMOS33`)**.
