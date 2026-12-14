# OpenStrata — Explicit Engineering Limitations & Known Hazards

> **Status:** `[WIP, Work In Progress]` — Engineering Transparency Ledger

Every physical and computational boundary in OpenStrata has hard limits. Documenting these limits up front prevents wasted bench time and prevents claiming performance that the hardware cannot physically deliver.

---

## 1. RF & Analog Front-End Limitations (Reclaimed Can Tuner)

1. **Unverified $V_{\text{tune}}$ Supply Architecture (5 V Internal Boost vs. External 33 V):**
   - The inspected PCI capture card (`NXP SAA7130HL`, `TSG0837`, unpopulated `U3` EEPROM) does not show an obvious external discrete boost inductor/Schottky pair on its top face near the tuner, whereas the can tuner interior contains an axial green inductor. Many Philips FI12xx-era OEM tuners integrate an internal 5 V $\to$ 33 V DC-DC converter, while others require an external 30–33 V (< 2 mA) rail.
   - **Hazard:** Injecting 32 V into a 5 V-only tuner pin will permanently destroy the PLL IC. Continuity/trace inspection on the PCB underside and metal shield label check are mandatory before powering the module.
   - **Ripple Hazard (if external 33 V is required):** Driving varicaps directly from a switching step-up converter (e.g., MT3608) injects switching spurs and severe phase noise into the local oscillator; at least two cascaded RC low-pass stages (e.g., $1\text{ k}\Omega + 10\,\mu\text{F}$ each) are required.
2. **Mandatory RF AGC Polarization:**
   - The tuner LNA gain is controlled by an analog RF AGC line (typically ~1–4 V). Leaving AGC floating or tied blindly to the internal `TDA9800T` takeover loop when tapping IF can cause either 30–40 dB attenuation or complete LNA saturation/IMD3 overload from local FM/broadcast transmitters. Manual DAC/PWM-filtered or potentiometer AGC control is mandatory.
3. **SAW Filter (`EPCOS M1967D`) Insertion Loss & VSB Nyquist Slope:**
   - Standard M/N TV SAW filters exhibit **~15–20 dB insertion loss**, high/differential output impedance, and an asymmetric **Vestigial Sideband (VSB)** amplitude slope near the picture carrier (~45.75 MHz) rather than a flat SDR roof filter.
   - **Consequence:** A 50 Ω coaxial tap soldered directly after the SAW will load and detune the filter and deliver microvolt-to-millivolt levels far below ADC full scale. A low-noise **post-SAW buffer/amplifier (+15 to +20 dB)** is mandatory, and downstream digital FIR equalization is required for a flat waterfall spectrum.
4. **Phase 1 Analog Audio Limitation (`TDA9800T` + `4.5E` Ceramic Filter):**
   - The `TDA9800T` demodulates TV sound via a **4.5 MHz intercarrier beat** between picture and sound carriers. Commercial broadcast FM (88–108 MHz) lacks a picture carrier, so the `AF` pin will typically remain silent during initial FM bring-up; PLL lock validation must rely on `CVBS` slope detection on strong local stations or DC level shift on `CVBS`/AGC.
5. **Local Oscillator Phase Noise, Tuning Granularity & Dynamic Range:**
   - Reclaimed consumer TV tuners are not instrumentation-grade RF front-ends: LO phase noise, reciprocal mixing, and front-end IIP3 limit ultimate weak-signal sensitivity and SFDR compared to dedicated RFIC SDR transceivers.
6. **PCI Board I2C Bus Back-Powering Trap:**
   - Testing tuner I2C while still soldered onto an unpowered PCI capture board allows the ESD clamping diodes of the unpowered `SAA7130HL` to clamp `SDA`/`SCL` near ~0.6 V and lock the bus. Desolder or isolate bus series resistors before I2C bring-up.

---

## 2. Bandpass Sampling & ADC Limitations

1. **Aperture Jitter Sensitivity at ~45 MHz IF:**
   - Sampling a $45\text{ MHz}$ IF signal in the 3rd Nyquist zone makes SNR directly sensitive to sampling clock jitter:
     $$\text{SNR}_{\text{jitter}} = -20 \log_{10}(2 \pi f_{\text{in}} \sigma_t)$$
   - At $f_{\text{in}} = 45\text{ MHz}$, keeping jitter-limited SNR above 72 dB requires $\sigma_t < 0.89\text{ ps}_{\text{rms}}$. **Internal FPGA PLLs (`EHXPLLL` / `rPLL`) have far higher period/cycle-to-cycle jitter (tens to hundreds of picoseconds)** and MUST NOT clock the ADC. A dedicated low-phase-noise crystal oscillator (36 MHz) must clock the ADC directly and feed the FPGA clock input.
2. **Rejection of 1-Bit FPGA LVDS $\Delta\Sigma$ Sampling at 45 MHz / 36 MSPS:**
   - While 1-bit LVDS comparators on ECP5 can implement oversampled baseband $\Delta\Sigma$ ADCs for HF (0–30 MHz), running a 1-bit comparator at 36 MSPS on a 45 MHz IF without a true bandpass feedback loop degrades into a hard limiter with severe capture effect and poor AM/SSB dynamic range. A true multi-bit ADC (`AD9226`, 12-bit, 750 MHz FPBW) is required for real SDR performance.
3. **Aliasing of Out-of-Band Noise & Harmonics:**
   - Bandpass sampling folds thermal noise from all Nyquist zones below the ADC's 750 MHz analog bandwidth into the 1st Nyquist zone unless rejected by the pre-ADC SAW + buffer bandpass response.

---

## 3. FPGA Target Limitations (`iCESugar-Pro v1.3 + Dock`)

1. **Compute & Memory Ceiling (`LFE5U-25F-6BG256C`):**
   - Resources: **24,288 LUT4**, **56 EBR blocks (1,008 Kbit)**, **28 `MULT18X18` DSP slices**, 2 `EHXPLLL` PLLs, **no hard SERDES** (`LFE5U`, not `LFE5UM`).
   - Fits 1–2 wideband DDC channels (NCO + CIC + symmetry-folded compensation FIR + Gray CDC FIFO + SPI/PARLIO framer) comfortably, but **cannot** host large multi-channel polyphase channelizers + massive FFTs simultaneously without time-multiplexed folding or moving to an `LFE5U-45F/85F` or Xilinx/Altera fabric.
2. **Dock / Ext-Board Pinout Caveats (Muse Lab Carrier):**
   - Known community-documented carrier board caveats on the `iCESugar-Pro` Ext-Board: **P4** has two unconnected pins, and **P5** shares four pins with the onboard **iCELink (DAPLink)** debugger. High-speed ADC buses (`AD9226` 12-bit parallel + clock + OTR) and host links MUST be mapped to clean, unshared headers (`P2`, `P3`, `P6` or clean SODIMM breakout groups) after cross-checking `schematic/iCESugar-Pro-v1.3.pdf` and `doc/LFE5U-25F-5BG256-Pinout.csv`.
3. **Onboard 25 MHz Clock:**
   - The onboard 25 MHz crystal oscillator is suitable for control/CSR logic and blinky/bring-up, **not** as a direct 36 MSPS ADC clock without an external low-jitter oscillator.
4. **Open-Source Toolchain Coverage Across Secondary FPGA Templates:**
   - Lattice ECP5 (`Yosys` + `nextpnr-ecp5` + `Project Trellis`) has mature 100% open-source support.
   - Gowin `GW5A-25` (`Apicula` + `nextpnr-himbaechel`) has evolving open-source support; hard IPs and final STA sign-off may require **Gowin EDA**.
   - AMD/Xilinx 7-Series and Intel/Altera Cyclone require **Vivado** / **Quartus** for full timing closure and bitstream generation.

---

## 4. Compute Target Limitations (`ESP32-P4 Rev 1.3` & Others)

1. **ESP32-P4 Silicon Rev 1.3 Ecosystem Break (`esp-hal` Incompatibility):**
   - Bare-metal Rust `esp-hal` dropped support for ESP32-P4 pre-v3.0 silicon. **ESP-IDF (v5.5.3+ / v6.x)** MUST be used with `CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y`.
   - **Mutual Binary Incompatibility:** Espressif documents >50 hardware/register/L2MEM changes between Rev 1.x and Rev 3.x; firmware built for Rev 1.3 **will not boot** on Rev 3.x and vice versa.
   - **Clock Ceiling:** Rev 1.3 defaults to **360 MHz** HP dual-core RISC-V (vs. 400 MHz on Rev 3.x).
   - **Errata:** Pre-v3.0 chips have documented errata in FPU CSR `EXT_ILL_CSR`, CLIC latency, and HW loop logic (Espressif *ESP32-P4 Chip Revision v3.x User Guide*).
2. **ESP32-P4 Wireless Dependency:**
   - The ESP32-P4 SoC has **no integrated Wi-Fi/BLE radio**; Wi-Fi 6 on carrier boards (such as Waveshare ESP32-P4-WIFI6-POE-ETH) is bridged via an external companion chip (e.g., ESP32-C6 over SDIO). High-bandwidth continuous I/Q streaming should prioritize **100 Mbps Ethernet (EMAC / PoE)** over SDIO-bridged Wi-Fi.
3. **Host Bandwidth Envelope:**
   - At `250 kSPS` complex `Q1.15` (32 bits/sample), raw I/Q throughput is **8 Mbps** (comfortable over SPI/I2S/Ethernet).
   - At `2 MSPS` complex `Q1.15`, raw throughput reaches **64 Mbps**, exceeding basic SPI and saturating 100 Mbps Ethernet overhead unless using **PARLIO RX** locally and decimating/demodulating or sending compressed FFT/audio over Ethernet.
4. **Linux SBC Real-Time Determinism:**
   - Standard non-PREEMPT_RT Linux kernels on Orange Pi RV2 / Orange Pi 6 Plus / Rockchip RK3588 can suffer millisecond scheduling jitter; FPGA-side elastic buffering (using the iCESugar-Pro's 32 MB SDRAM or deep BRAM FIFOs) is required to prevent I/Q sample drops under Linux.

---

## 5. Verification & Methodology Limitations

1. **Simulation Is Not Silicon Proof:** Verilator/Cocotb verify cycle-accurate RTL math and protocols, and QEMU verifies software logic, but neither models physical PCB SI/crosstalk, analog aperture jitter, RF grounding leakage, or real silicon non-coherent cache race conditions. Bench validation with oscilloscope/logic analyzer/RF generator remains mandatory.
2. **Empirical Benchmarks Are Not Formal WCET:** Measuring `mcycle` histograms on ESP32-P4 provides empirical latency envelopes (`p50`/`p99`/`max`), not formal mathematical WCET guarantees under arbitrary FreeRTOS/Ethernet interrupt storms.
