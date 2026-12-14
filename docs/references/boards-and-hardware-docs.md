# Boards, Silicon, and Hardware Reference Dossier

> **Status:** `[WIP, Work In Progress]` — Datasheet-Verified Hardware Registry
>
> **Golden Rule:** Never guess pinouts, bank voltages (`VCCIO`), PLL frequency ranges, or IC rails. Every pin assignment committed to `.lpf`/`.cst`/`.xdc`/`.qsf` or firmware must cite the exact schematic or vendor CSV verified below.

---

## 1. Primary FPGA Target — Muse Lab iCESugar-Pro v1.3 + Dock (ExtBoard)

Verified directly against physical hardware photographs (`iCESugar-Pro v1.3` SODIMM + Dock variant) and the official Muse Lab repository (`https://github.com/wuxx/icesugar-pro`).

### 1.1 Verified Module Specifications (`iCESugar-Pro v1.3` SODIMM Core)
* **FPGA Silicon:** **Lattice ECP5 `LFE5U-25F-6BG256C`** (CABGA256 package, speed grade `-6`, 40 nm CMOS).
  * Logic: **24,288 LUT4** (24k LEs)
  * Embedded Memory: **56 EBR blocks** (**1,008 Kbit** Block RAM) + distributed RAM
  * DSP Resources: **28 sysDSP slices** (`MULT18X18` + `ALU54B` cascade-capable)
  * Clocking: **2 `EHXPLLL` PLLs** + dedicated global clock networks
* **On-Module SDRAM:** **ISSI `IS42S16160B-6BL`** (32 MB / 256 Mbit, 16-bit data bus) — suitable for large IQ capture buffers or LiteX soft-core extensions.
* **On-Module SPI Flash:** **Winbond `W25Q256JV`** (32 MB / 256 Mbit Quad-SPI NOR Flash).
* **On-Module Debugger / Programmer:** **iCELink** (ARM Cortex-M0 CMSIS-DAP via USB Type-C) supporting drag-and-drop bitstream flashing, JTAG (`openFPGALoader`), and bridged USB-UART.
* **Storage:** On-module underside **MicroSD card slot**.
* **Form Factor:** **200-pin SODIMM edge connector** mated into the **iCESugar-Pro ExtBoard / Dock** (exposing PMOD headers, GPIOs, HDMI, and expansion interfaces).

### 1.2 Verified Core Pinout (`wuxx/icesugar-pro` `.lpf` files)

| Signal | Site (CABGA256) | I/O Standard | Verified Source | Notes |
| :--- | :---: | :---: | :--- | :--- |
| `clk25_i` (25 MHz XTAL) | **`P6`** | `LVCMOS33` | `src/25F/uart_tx/top.lpf`, `blink.lpf` | Primary system clock (`FREQUENCY PORT 25 MHZ`). Do **not** use its PLL output to clock the 45 MHz undersampling ADC (see ADR-0004). |
| `icelink_uart_tx_o` | **`B9`** | `LVCMOS33` | `src/25F/uart_tx/top.lpf`, `top_bg256.lpf` | FPGA TX $\to$ iCELink UART3 RX |
| `icelink_uart_rx_i` | **`A9`** | `LVCMOS33` | `src/25F/litex_linux/top_bg256.lpf` | iCELink UART3 TX $\to$ FPGA RX |
| `led_r_o` / `led_g_o` / `led_b_o` | **`A11` / `B11` / `A12`** | `LVCMOS33` | `src/25F/blink/blink.lpf` | On-module RGB status LED |
| **Dock / ExtBoard PMOD & Expansion Headers** | *Pending Physical Dock Verification* | `LVCMOS33` (3.3 V) | `schematic/iCESugar-Pro-v1.3.pdf` + `doc/eDM-200P.pdf` | **DO NOT GUESS.** Verify every ADC data bit, dedicated external `adc_clk_i` clock-capable pin (`PCLK`), and SPI/PARLIO pins against the Dock silkscreen + schematic upon hardware arrival. |

### 1.3 Official Documentation Links (Lattice ECP5 & Muse Lab)
* **Muse Lab Official Repo & Schematics:** `https://github.com/wuxx/icesugar-pro`
  * `schematic/iCESugar-Pro-v1.3.pdf` (Module schematic)
  * `doc/SODIMM-200P.pdf` & `doc/eDM-200P.pdf` (SODIMM edge & Dock/ExtBoard mapping)
  * `doc/LFE5U-25F-5BG256-Pinout.csv` & `doc/ECP5U25Pinout.csv` (Full BGA ballout & PCLK locations)
  * `doc/IS42S16160B.pdf` (SDRAM datasheet) & `doc/w25q256jv.pdf` (SPI Flash datasheet)
* **Lattice Official ECP5 Manuals:**
  * `FPGA-DS-02012`: *ECP5 and ECP5-5G Family Data Sheet*
  * `FPGA-TN-02032`: *ECP5 and ECP5-5G sysIO Usage Guide*
  * `TN1263` (`FPGA-TN-02008`): *ECP5 and ECP5-5G sysCLOCK PLL/DLL Design and Usage Guide*
  * `FPGA-TN-02010`: *ECP5 and ECP5-5G sysDSP Usage Guide*
  * `FPGA-TN-02050`: *ECP5 and ECP5-5G Programming External SPI Flash / JTAG*

---

## 2. High-Capacity Portable FPGA Target — AMD/Xilinx Artix-7 `XC7A50T` (Muse Lab Colorlight i9+ v6.1 + Ext-Board)

Cross-referenced against Muse Lab's official Colorlight repository (`https://github.com/wuxx/Colorlight-FPGA-Projects`), `litex-hub/litex-boards` (`colorlight_i9plus.py`), and open-source `openXC7` platform definitions.

### 2.1 Module Specifications (`Colorlight i9+ v6.1` + Muse Lab Ext-Board)
* **FPGA Silicon:** **AMD/Xilinx Artix-7 `XC7A50T-1FGG484`** (28 nm CMOS, FGG484 package, speed grade `-1`).
  * Logic: **52,160 Logic Cells** (~32,600 LUT6)
  * Embedded Memory: **2,700 Kbit** Block RAM (`75 × RAMB36E1`)
  * DSP Resources: **120 `DSP48E1` slices** (25×18 signed multiplier + 25-bit pre-adder + 48-bit accumulator with dedicated `PCOUT`/`PCIN` cascade)
  * Clocking: **5 × `MMCME2_ADV`** + **5 × `PLLE2_ADV`** + dedicated `MRCC`/`SRCC` clock-capable I/O pins
* **On-Module SDRAM:** **8 MB SDR SDRAM** (`EM638325BK`, 32-bit data bus). *Hardware wiring caveat verified from `wuxx/Colorlight-FPGA-Projects`:* `CKE` tied to `VCC`, `CS` and all four `DQM` pins tied to `GND` (supports full 32-bit word writes only; no byte-mask writes).
* **On-Module SPI Flash:** **16 MB Quad-SPI NOR Flash**.
* **On-Module Network PHYs:** **2× Broadcom `B50612D` Gigabit RGMII Ethernet PHYs** (`eth0` / `eth1`) — enables direct FPGA-to-LAN **VITA-49.2 UDP** wideband streaming without passing high-rate I/Q through a microcontroller SPI port.
* **Ext-Board (Muse Lab `i9+ Ext-Board`):** 200-pin DDR2-style SODIMM slot, onboard **CH347** USB-C JTAG/UART debugger (`openFPGALoader`), PMOD and expansion headers.

### 2.2 Reference Signals (Verify Against `colorlight_i9plus_v6.1.md` Before `.xdc` Freeze)

| Signal | Site (FGG484) | I/O Standard | Cross-Reference Status | Notes |
| :--- | :---: | :---: | :--- | :--- |
| `clk25_i` (25 MHz XTAL) | **`K4`** *(to verify)* | `LVCMOS33` | Reported in `litex-boards` / `jop-spinalhdl` vs. `colorlight_i9plus_v6.1.md` | System/control clock only; do **not** clock the 45 MHz undersampling ADC from `MMCME2_ADV`. |
| `led_d2_o` | **`A18`** *(to verify)* | `LVCMOS33` | Reported in community `colorlight_i9plus` boards | On-module status LED `D2`. |
| **External `adc_clk_i` & Ext-Board Headers** | *Pending Physical Ext-Board Verification* | `LVCMOS33` | `schematic/i9plus-extboard.pdf` + `doc/i9plus-v6.1-extboard-pinout.png` | **DO NOT GUESS.** Assign `adc_clk_i` strictly to an `MRCC`/`SRCC` pin in the ADC data bank. Set `CFGBVS VCCO` and `CONFIG_VOLTAGE 3.3`. |

### 2.3 Official Documentation Links (Muse Lab Colorlight i9+ & AMD 7-Series)
* **Muse Lab Official Repo & Schematics:** `https://github.com/wuxx/Colorlight-FPGA-Projects`
  * `colorlight_i9plus_v6.1.md` (Full reversed SODIMM-200P pinout)
  * `schematic/i9plus-extboard.pdf` (Muse Lab i9+ Ext-Board schematic)
  * `doc/i9plus-v6.1-pinout.png` & `doc/i9plus-v6.1-extboard-pinout.png`
  * `doc/B50612D-datasheet.pdf` (Broadcom Gigabit RGMII PHY) & `doc/E_ETRON_EM_EM638325BK.PDF` (SDRAM)
  * `demo/i9plus/` (`bscan_spi_xc7a50t.bit`, `xc7a50t-pin-scan.bit`)
* **AMD/Xilinx 7-Series Official Manuals:**
  * `DS180` / `DS181`: *7 Series FPGAs Overview* & *Artix-7 FPGAs Data Sheet (DC and AC Switching Characteristics)*
  * `UG479`: *7 Series DSP48E1 Slice User Guide*
  * `UG472`: *7 Series FPGAs Clocking Resources User Guide*
  * `UG473`: *7 Series FPGAs Memory Resources User Guide*
  * `UG471`: *7 Series FPGAs SelectIO Resources User Guide*
  * `UG903`: *Vivado Design Suite User Guide: Using Constraints*
* **Open-Source Artix-7 Ecosystem:** `openXC7` (`Yosys` + `nextpnr-xilinx` + `prjxray`), `meriac/OpenXC7-LiteX` (`examples/colorlight_i9plus/`), `litex-hub/litex-boards` (`litex_boards/platforms/colorlight_i9plus.py`).

---

## 3. Additional Portable FPGA Target Templates

| Target Family / Board | Silicon | Key Resources | Constraint Files | Official Documentation |
| :--- | :--- | :--- | :--- | :--- |
| **Sipeed Tang Primer 25K (Dock)** | Gowin `GW5A-LV25MG121` (22 nm) | 23,040 LUT4, 56 B-SRAM (1,008 Kbit), 3× PMOD + 40-pin header, onboard USB-JTAG | `.cst` + `.sdc` | Gowin `DS1103` (GW5A-25 Data Sheet), `UG287` (DSP), `UG289` (IO), Sipeed Tang Primer 25K Wiki |
| **Generic AMD/Xilinx 7-Series / Zynq** | Artix-7 (`XC7A35T`/`100T`) or Zynq-7000 | LUT6, `DSP48E1`, `RAMB36E1`, AXI4-Lite/AXI-DMA | `.xdc` | AMD `UG479`, `UG472`, `UG473`, `UG903` |
| **Intel/Altera Cyclone V / 10** | Cyclone V (`5CEBA4`/`5CSEMA5`) / Cyclone 10 LP | ALMs / LEs, variable-precision DSP blocks, M10K/M9K RAM | `.qsf` + `.sdc` | Intel Cyclone V / 10 Device Handbook & Timing Analyzer User Guide |

---

## 4. Primary MCU Target — ESP32-P4 Revision 1.3 (ESP-IDF)

* **Silicon:** Espressif **ESP32-P4 Revision 1.3** — Dual-core 32-bit RISC-V (`RV32IMAFC` + 128-bit PIE SIMD extensions), **360 MHz** max CPU clock (Rev 1.3), LP core, 768 KB HP L2MEM + L1 cache, GDMA, Ethernet EMAC (RMII), `PARLIO` parallel I/O, I2C, SPI, I2S, ADC.
* **Critical Rev 1.3 SDK Configuration:**
  * `esp-hal` (bare-metal) does **not** support Rev < 3.0.
  * Target Rust triple: **`riscv32imafc-esp-espidf`** via `esp-rs/esp-idf` monorepo (`esp-idf-svc`, `esp-idf-hal`, `esp-idf-sys`) on **ESP-IDF v5.5.x or v6.x**.
  * Required `sdkconfig.defaults` flags:
    * `CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y`
    * `CONFIG_ESP32P4_REV_MIN_1=y`
    * `CONFIG_ESP32P4_REV_MIN_FULL=1`
  * Note: ESP32-P4 Ethernet MAC driver support in `esp-rs/esp-idf` was fixed in commit `9b8b65d` (`esp-rs/esp-idf#621`).
* **Official Documentation:**
  * *ESP32-P4 Technical Reference Manual (TRM)* & *ESP32-P4 Datasheet* (`https://docs.espressif.com/projects/esp-idf/en/latest/esp32p4/`)
  * *ESP32-P4 Chip Revision v3.x User Guide* (`https://documentation.espressif.com/esp32-p4-chip-revision-v3.x_user_guide_en.pdf`)
  * *ESP-IDF PARLIO RX, GDMA, EMAC, I2C, SPI API Reference* (`https://docs.espressif.com/projects/esp-idf/en/latest/esp32p4/api-reference/peripherals/parlio.html`)

---

## 5. Portable Host Templates (MCUs & Linux SBCs)

| Platform | SoC / ISA | Control Bus Adapter | High-Rate I/Q Path | Official Reference |
| :--- | :--- | :--- | :--- | :--- |
| **STM32H7 / G4 / U5** | ARM Cortex-M7 / M4 / M33 | `embassy-stm32` (`embedded-hal` 1.0) | SPI / SAI / FMC + DMA (32 B cache-line / MPU non-cacheable) | ST RM0433 (STM32H7), ARMv7-M / ARMv8-M Architecture Reference Manual |
| **Orange Pi RV2** | SpacemiT K1 / Ky X1 (8-core RV64GCB + RVV 1.0) | `linux-embedded-hal` (`/dev/i2c-*`, `/dev/spidev*`, `gpiod`) | `spidev` / UDP VITA-49 / Linux IIO | RISC-V Privileged Spec, Orange Pi RV2 User Manual |
| **Orange Pi 6 Plus** | CIX Sky1 (ARMv9 AArch64) | `linux-embedded-hal` | Gigabit/2.5G Ethernet VITA-49 / PCIe / SPI / `FutureSDR` | ARM ARM (A-profile), Linux kernel IIO & UIO docs |
| **Rockchip RK3588 / RK3566** | ARM Cortex-A76/A55 (AArch64) | `linux-embedded-hal` | SPI / PCIe / Ethernet VITA-49 / `FutureSDR` | Rockchip RK3588 TRM, Linux kernel `spidev` & `libiio` |

---

## 6. Reference RF Analog Front-End & Digitizer Bench Dossier

### 6.1 Salvaged TV Can Tuner (Donor PCI Card Inspection)
* **Donor PCI Card:** `NXP SAA7130HL` (lot `TSG0837`, `32.110 MHz` crystal `Y2`, EEPROM `U3` unpopulated).
* **Inside Can Tuner (Verified Visually):**
  * **SAW Filter:** **`EPCOS M1967D`** — TV VSB IF filter (standard M/N, ~41.25–45.75 MHz passband, ~15–20 dB insertion loss, differential high-Z output).
  * **IF Demodulator:** **`Philips/NXP TDA9800T`** + **`4.5E`** (4.5 MHz) ceramic intercarrier filter.
  * **Synthesizer:** Philips 4-byte I2C PLL family (`TSA552x`/`TDA650x` class, 7-bit address `0x60`–`0x63`).
* **Mandatory Pre-Power Bench Checklist (Before Desoldering / Wiring):**
  1. Map all 10 can-tuner pins via continuity on the donor board (`SDA`/`SCL` to `U3` pads / `SAA7130HL`, `CVBS`, `AF`, `AGC`, `+5 V`, `GND`, and inspect whether `$V_{tune}$` is 33 V external or 5 V internal DC-DC).
  2. Never power I2C on the donor card with an unpowered `SAA7130HL` connected (ESD diode clamping).
  3. Level-shift 5 V tuner I2C safely to 3.3 V (BSS138 MOSFET shifter or 3.3 V pull-ups if $V_{IH} \le 3.0\text{ V}$ confirmed).
  4. Provide controlled RF AGC voltage (potentiometer or filtered PWM/DAC) — never leave AGC floating.
  5. Insert a **post-SAW ~15–20 dB RF buffer/LNA** before coaxial feed to the ADC.

### 6.2 Reference External Digitizer & Clock
* **ADC:** **Analog Devices `AD9226`** (12-bit, up to 65 MSPS, >200 MHz full-power analog input bandwidth, 3.3 V/5 V CMOS breakout with SMA input — verify I/O bank voltage `DRVDD = 3.3 V` before connecting to ECP5 or Artix-7 `LVCMOS33` pins!).
  * Official Datasheet: Analog Devices *AD9226 12-Bit, 65 MSPS A/D Converter Data Sheet*.
* **Dedicated Sample Clock:** Low-jitter **36.000 MHz** (or **40.000 MHz**) 3.3 V CMOS crystal oscillator ($\sigma_t < 2\text{ ps}$ RMS) distributed with matched short series-terminated traces to both `AD9226 CLK` and the target FPGA dedicated clock input (`PCLK` on ECP5, `MRCC`/`SRCC` on Artix-7 `XC7A50T`).
