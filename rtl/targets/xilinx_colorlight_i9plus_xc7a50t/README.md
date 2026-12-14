# FPGA Target — Muse Lab Colorlight i9+ v6.1 (`AMD/Xilinx Artix-7 XC7A50T-1FGG484`) + Ext-Board `[WIP]`

* **Status:** Configured High-Headroom Multi-Vendor Target (zero-code specification skeleton — no RTL committed yet).
* **Module & Carrier:** **Colorlight i9+ v6.1** (200-pin DDR2 SODIMM edge connector) mated into the **Muse Lab `i9plus-extboard` (Dock)** with onboard **CH347 USB-C JTAG + UART** programmer.
* **Silicon:** **AMD/Xilinx Artix-7 `XC7A50T-1FGG484`** (28 nm CMOS, speed grade `-1`).
  * **Logic:** 52,160 Logic Cells (~32,600 LUT6 / 65,200 Flip-Flops).
  * **DSP Slices:** **120× `DSP48E1`** (25×18 signed multiplier + **25-bit pre-adder** + 48-bit accumulator) — ~4.3× the DSP count of `LFE5U-25F`, enabling multi-channel DDCs, symmetry-folded sharp FIRs, Farrow ASRC, or hardware QR-RLS/FFT acceleration directly inside the FPGA.
  * **Block RAM:** **2,700 Kbit** (75× `RAMB36E1` / 150× `RAMB18E1`).
  * **Clock Management:** 5× `MMCME2_ADV` + 5× `PLLE2_ADV` + regional/global clock buffers (`BUFG`, `BUFIO`, `BUFR`).

## On-Module Peripherals (Colorlight i9+ v6.1)

Verified against `wuxx/Colorlight-FPGA-Projects` (`colorlight_i9plus_v6.1.md`, `schematic/i9plus-extboard.pdf`) and `litex-hub/litex-boards` (`colorlight_i9plus.py`):

* **Dual Gigabit Ethernet PHYs:** 2× Broadcom **`B50612D`** (RGMII) — unlocks a direct **FPGA $\to$ Gigabit UDP/VITA-49.2** wideband streaming path (up to tens of MSPS complex I/Q) without bottlenecking through an MCU SPI/PARLIO bus.
* **SDRAM:** **8 MB 32-bit SDR SDRAM** (`EM638325BK6H` class).
  * **Critical Hardware Caveat:** On the Colorlight i9+ v6.1 module, SDRAM `CKE` is tied high and `CS` + `DQM[3:0]` are tied low (per `wuxx/Colorlight-FPGA-Projects` reverse-engineering notes). Byte masking is unavailable — controllers must issue **whole 32-bit word writes** only.
* **SPI NOR Flash:** 16 MB SPI Flash (configure `BITSTREAM.CONFIG.SPI_BUSWIDTH 1` unless QSPI wiring is verified on the exact board revision).
* **Debug / Bring-Up Interface (`i9plus-extboard`):** Onboard **CH347** USB-C JTAG & UART bridge (`openFPGALoader -c ch347_jtag ...` or Vivado / openXC7 flow).
* **Community-Reported Base Balls (MUST Re-Verify Against `colorlight_i9plus_v6.1.md` Before Flashing):**
  * 25 MHz crystal oscillator: reported on ball `K4` (`LVCMOS33`, to verify against official pin table before `.xdc` freeze).
  * User LED `D2`: reported on ball `A18` (`LVCMOS33`, to verify before `.xdc` freeze).

## Supported Toolchains (Dual Open-Source + Vendor Flow)

1. **100% Open-Source (`openXC7`):**
   * `Yosys` (`synth_xilinx -family xc7`) $\to$ `nextpnr-xilinx` (using `prjxray` chipdb for `xc7a50tfgg484-1`) $\to$ `fasm2frames` / `xc7frames2bit` (`fpga-as`) $\to$ `openFPGALoader`.
   * Proven in open-source community builds on Colorlight i9+ v6.1 (`meriac/OpenXC7-LiteX`, `zssllym/nes-on-colorlight-i9plus`, `Nickster90s/avb-usb-host`).
2. **Official Vendor Flow (AMD Vivado Batch Mode):**
   * Driven via **FuseSoC + Edalize** (`vivado -mode batch`) for full vendor STA closure, `DSP48E1` pre-adder packing inspection, and hardened IP evaluation when desired.

## Planned Target Shell Artifacts & Mandatory Bring-Up Checklist

* `top_colorlight_i9plus_xc7a50t.sv` — Thin board wrapper (`clk25` system/control clock, external dedicated `adc_clk_i` via `IBUF`/`BUFG`, async-assert/sync-deassert reset synchronizers, `spi_to_csr` or optional `axil_to_csr` / RGMII VITA-49 bridge).
* `colorlight_i9plus_xc7a50t.xdc` — Verified pinout, `CFGBVS VCCO`, `CONFIG_VOLTAGE 3.3`, `create_clock` for 25 MHz + external 36/40 MHz ADC XO, and strictly scoped CDC `set_max_delay -datapath_only` constraints.
* **Pre-Flash Verification Gates:**
  1. Cross-check every Ext-Board PMOD/header ball against `wuxx/Colorlight-FPGA-Projects/blob/master/colorlight_i9plus_v6.1.md`, `doc/i9plus-v6.1-pinout.png`, `doc/i9plus-v6.1-extboard-pinout.png`, and `schematic/i9plus-extboard.pdf`.
  2. Route the external low-jitter ADC sample clock (36/40 MHz XO) strictly to an Artix-7 **MRCC or SRCC** clock-capable pin (`UG472`). Never clock the 45 MHz undersampling ADC from `MMCME2_ADV` / `PLLE2_ADV` (see ADR-0004).
  3. Verify `LVCMOS33` (3.3 V) bank voltage compatibility on all PMOD/ADC/host headers; never apply 5 V directly to Artix-7 HR I/O banks.
