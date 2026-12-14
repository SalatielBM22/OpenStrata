# FPGA Target — Muse Lab Colorlight i9+ v6.1 (`AMD/Xilinx Artix-7 XC7A50T-FGG484`) + Ext-Board `[WIP]`

* **Status:** High-DSP / Direct-1GbE Co-Primary FPGA Target (zero-code hardware skeleton & verification dossier).
* **Silicon:** **AMD/Xilinx Artix-7 `XC7A50T-FGG484`** (28 nm CMOS, 1.0 V `VCCINT`, High-Range `HR` I/O banks up to 3.3 V):
  * **Logic:** **52,160 Logic Cells** (~32,600 LUT6)
  * **DSP Resources:** **120 `DSP48E1` slices** (25×18 signed multiplier + pre-adder + 48-bit accumulator) — **>4×** the DSP capacity of `LFE5U-25F` (28 slices)
  * **Embedded Memory:** **75 `RAMB36E1` blocks** (**2,700 Kbit** Block RAM)
  * **Clocking:** **5 Clock Management Tiles (CMTs)** (`MMCME2_ADV` + `PLLE2_ADV`)
* **On-Module Peripherals (Verified against `wuxx/Colorlight-FPGA-Projects`, `colorlight_i9plus_v6.1.md`):**
  * **SDRAM (`U6`):** `M12L64322A` 8 MB SDRAM (`512K × 32-bit × 4 banks`)
  * **SPI Flash (`U12`):** `MX25L128` 16 MB SPI NOR Flash
  * **Dual Gigabit Ethernet PHYs (`U5`, `U9`):** 2× Broadcom **`B50612D`** (1 GbE)
  * **Carrier:** 200-pin DDR2-SODIMM edge connector mated into the **Muse Lab `i9plus-extboard`** (`schematic/i9plus-extboard.pdf`)

---

## Architectural Capabilities Unlocked on `XC7A50T`

Because the `XC7A50T` provides **120 `DSP48E1` slices** and **dual 1 GbE PHYs**, it acts as OpenStrata's high-capacity FPGA tier without modifying a single line of `rtl/core/`:

1. **Direct FPGA-to-Ethernet VITA-49.2 Streaming:** Can stream wide baseband I/Q frames (several MSPS) directly over Gigabit Ethernet (`B50612D` + LiteEth/UDP VRT) to Linux SBCs (`Orange Pi RV2`, `Orange Pi 6 Plus`, `RK3588`) or desktop workstations, bypassing MCU SPI/PARLIO bandwidth ceilings.
2. **Advanced On-Chip Multirate & Filtering:** Accommodates multi-stage **Half-Band** + **Modified/Transposed Farrow ASRC**, **FRM/IFIR** sharp channel filters, or multi-channel polyphase channelizers directly in silicon.
3. **Hardware-Accelerated Adaptive & Time-Frequency Co-Processing:** Sufficient DSP/BRAM budget for fixed-point **QR-RLS** (Givens rotation) adaptive RFI cancellation or pipelined on-chip STFT spectrogram pre-processing.

---

## Dual Toolchain Strategy (`openXC7` + AMD Vivado)

| Toolchain | Flow | Status & Known Caveats |
| :--- | :--- | :--- |
| **Open-Source (`openXC7`)** | `Yosys` $\to$ `openXC7/nextpnr` (`nextpnr-xilinx`) $\to$ `prjxray` / `prjxray-db` $\to$ `fasm2frames` / `xc7frames2bit` $\to$ `OpenOCD` / `openFPGALoader` | Ideal for Linux/WSL2 CI and reproducible open builds. **Known caveats to respect:** (1) `PLLE2_ADV` requires `COMPENSATION="INTERNAL"` with direct `CLKFBOUT` $\to$ `CLKFBIN` wiring (no intermediate `BUFG` on feedback) to avoid DRC/non-functional bitstreams; (2) `ICAPE2` and full timing-driven STA lag Vivado. |
| **Vendor Sign-Off (`AMD Vivado`)** | Native synthesis, P&R, and full worst-case corner Static Timing Analysis (`.xdc`) | Mandatory for final STA sign-off (setup, hold, recovery, removal, CDC `set_max_delay -datapath_only`) and RGMII 1 GbE timing closure. |

---

## Mandatory Pinout & Electrical Verification Checklist (Zero Guessed Pins)

Before creating `colorlight_i9plus_v6_1.xdc` and `top_colorlight_i9plus_xc7a50t.sv`:

1. **Authoritative Pin Sources Only:** Extract every board pin strictly from `wuxx/Colorlight-FPGA-Projects`:
   * `colorlight_i9plus_v6.1.md` (updated pin assignments for JTAG, Clock, LED, `U12` SPI Flash, `U6` SDRAM, `U5`/`U9` `B50612D`, DDR2-SODIMM-200P)
   * `schematic/i9plus-extboard.pdf` (Ext-Board PMOD and expansion header mapping)
2. **Dedicated External ADC Clock Pin (`MRCC`/`SRCC`):** Route the external low-jitter 36/40 MHz ADC crystal oscillator (`adc_clk_i`) strictly to an Artix-7 **Multi-Region (`MRCC`)** or **Single-Region (`SRCC`)** clock-capable pin (`UG472`). Never source the 45 MHz undersampling ADC clock from an internal `MMCME2_ADV` / `PLLE2_ADV` (ADR-0004).
3. **3.3 V HR Bank Protection (`DS181`):** Artix-7 HR bank absolute maximum input voltage is `VCCO + 0.55 V` (recommended max `VCCO + 0.20 V`). Confirm `AD9226` `DRVDD = 3.3 V` and level-shift any 5 V tuner/control lines before connecting to `i9plus-extboard` headers.
4. **Control Bridge Selection:** Use `rtl/bridges/spi_to_csr.sv` when attached to ESP32-P4/STM32/Orange Pi, or `rtl/bridges/axil_to_csr.sv` if instantiated inside a LiteX / MicroBlaze / VexRiscv soft-SoC using the onboard 8 MB SDRAM and 1 GbE PHY.
