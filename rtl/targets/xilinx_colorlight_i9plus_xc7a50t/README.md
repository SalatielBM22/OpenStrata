# FPGA Target — AMD/Xilinx Artix-7 `XC7A50T` (Muse Lab Colorlight i9+ v6.1 + Ext-Board) `[WIP]`

* **Status:** Concrete High-Capacity Portable FPGA Target (configuration skeleton — no RTL code committed yet).
* **Module:** **Colorlight i9+ v6.1** (200-pin DDR2-style SODIMM carrier) paired with **Muse Lab i9+ Ext-Board** (onboard **CH347** USB-C JTAG + UART bridge and PMOD/GPIO expansion headers).
* **Silicon:** **AMD/Xilinx Artix-7 `XC7A50T-1FGG484`** (28 nm CMOS, FGG484 package):
  * **Logic:** 52,160 Logic Cells (~32,600 LUT6)
  * **DSP Resources:** **120 `DSP48E1` slices** (25×18 signed multiplier + 25-bit pre-adder + 48-bit accumulator with dedicated cascade paths)
  * **Embedded Memory:** **2,700 Kbit** Block RAM (`75 × RAMB36E1`)
  * **Clocking:** `5 × MMCME2_ADV` + `5 × PLLE2_ADV` + dedicated global/regional clock buffers (`BUFG`/`BUFR`/`MRCC`/`SRCC`)
* **On-Module Peripherals (Cross-Referenced via `wuxx/Colorlight-FPGA-Projects` & `litex-boards`):**
  * **25 MHz Crystal Oscillator** (system/control clock; community pinouts map to ball `K4` — MUST be re-verified against `wuxx/Colorlight-FPGA-Projects/colorlight_i9plus_v6.1.md` before final `.xdc` commit; never clock the 45 MHz undersampling ADC from `MMCME2_ADV` per ADR-0004).
  * **8 MB SDR SDRAM** (`EM638325BK`, 32-bit bus; note hardware strap: `CKE=VCC`, `CS=GND`, `DQM=GND` — full 32-bit word writes only, no byte masking).
  * **16 MB Quad-SPI NOR Flash**.
  * **2× Broadcom `B50612D` Gigabit RGMII Ethernet PHYs** (`eth0` / `eth1`) — enables **direct FPGA-to-LAN VITA-49.2 UDP wideband I/Q streaming** (up to multi-MSPS raw baseband) bypassing microcontroller SPI bottlenecks.
  * **User LED `D2`** (community pinouts map to `A18` — verify on physical module).

## Dual Toolchain Support (FuseSoC / Edalize)
1. **100% Open-Source (`openXC7`):** `Yosys` + `nextpnr-xilinx` + `prjxray` (`fasm2frames` + `xc7frames2bit`) + `openFPGALoader` (CH347 JTAG).
2. **Official Vendor Flow:** **AMD Vivado** (full native STA closure for setup/hold/recovery/removal and high-speed RGMII / `DSP48E1` timing).

## Why `XC7A50T` Unlocks Advanced OpenStrata DSP Modes
Compared to the 28-DSP `LFE5U-25F` primary target (`iCESugar-Pro v1.3`), the `XC7A50T`'s **120 `DSP48E1` slices**, **75 `RAMB36E1` blocks**, and **dual Gigabit RGMII PHYs** support optional advanced RTL blocks without modifying `rtl/core/` contracts:
* Multi-stage **Half-Band / IFIR / FRM** channelizers and **Iterated FFA** parallel FIR accelerators.
* Hardware **Modified / Transposed Farrow ASRC** subfilters for arbitrary decimation and timing recovery.
* On-FPGA **QR-RLS** / narrowband RFI notch engines and **dual-channel coherent DDC** (for switched-UCA / 2-antenna DOA experiments).
* Direct **Gigabit Ethernet VITA-49.2 UDP** streaming to Linux SBCs (`Orange Pi RV2`, `Orange Pi 6 Plus`, `Rockchip RK3588`) or desktop `FutureSDR` hosts.

## Mandatory Pinout & Bank Voltage Verification Checklist (Before Flashing)
1. Verify every Ext-Board PMOD/header ball against `wuxx/Colorlight-FPGA-Projects` (`colorlight_i9plus_v6.1.md`, `schematic/i9plus-extboard.pdf`, `doc/i9plus-v6.1-pinout.png`, `doc/i9plus-v6.1-extboard-pinout.png`) and `litex-hub/litex-boards` (`colorlight_i9plus.py`).
2. Route external low-jitter `adc_clk_i` (36/40 MHz XO) strictly to an Artix-7 **MRCC** or **SRCC** clock-capable pin in the same I/O bank as the `AD9226` data bus.
3. Confirm `CFGBVS = VCCO` and `CONFIG_VOLTAGE = 3.3` in `.xdc`, and verify `LVCMOS33` bank voltage before connecting any external ADC or MCU interface.
