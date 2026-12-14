# Explicit Engineering Limitations, Constraints, and Known Risks

> **Status:** `[WIP, Work In Progress]` — Risk & Limitation Register

Every credible engineering specification states clearly what the system **cannot** do, where physical or silicon boundaries lie, and which hazards can destroy hardware or invalidate measurements.

---

## 1. Silicon & Firmware Limitations

### L1. ESP32-P4 Revision 1.3 vs. `esp-hal` Deprecation
* **Fact:** Bare-metal `esp-hal` dropped support for ESP32-P4 silicon revisions earlier than v3.0 (`P4X`). The project's primary MCU board carries **ESP32-P4 Rev 1.3** (maximum CPU clock **360 MHz**, vs. 400 MHz on later revisions).
* **Mandatory Mitigation:** All ESP32-P4 firmware MUST build against **ESP-IDF** (v5.5.x or v6.x via the unified `esp-rs/esp-idf` monorepo, target `riscv32imafc-esp-espidf`) with `CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y` (and `CONFIG_ESP32P4_REV_MIN_1=y` / `CONFIG_ESP32P4_REV_MIN_FULL=1`) locked in `sdkconfig.defaults`.
* **Ecosystem Caveat:** `esp-idf-sys`, `esp-idf-hal`, and `esp-idf-svc` are community-maintained (`esp-rs/esp-idf`) with limited Espressif paid maintenance and fewer HIL tests than `esp-hal`. High-throughput peripherals like `PARLIO RX` or custom GDMA ring descriptors may require thin, audited `unsafe` bindings directly against `esp_idf_hal::sys` inside `targets/esp32p4-idf/`.

### L2. Hard Real-Time Bounds on FreeRTOS / Linux SBCs
* **Limitation:** Neither FreeRTOS (ESP-IDF) nor standard Linux kernels (Orange Pi RV2 / 6 Plus / RK3588) provide formal static Worst-Case Execution Time (WCET) proofs out of the box (Wilhelm et al., 2008).
* **Mitigation:** Empirical cycle/latency histograms (`p50`, `p99`, `p99.9`, `max`) will always be reported separately from formal WCET claims. Real-time DSP on ESP32-P4 is pinned to Core 1 with zero allocations; on Linux SBCs, RT threads require `PREEMPT_RT` / `SCHED_FIFO` + isolated CPUs for low-jitter streaming.

---

## 2. Analog Front-End & RF Physical Limitations

### L3. Salvaged TV Can Tuner (`EPCOS M1967D` + `TDA9800T`) Constraints
* **VSB Asymmetric Passband:** The `EPCOS M1967D` is a television Vestigial Sideband (VSB) SAW filter (NTSC/PAL-M standard, ~41.25–45.75 MHz) designed with an intentional Nyquist slope around the video carrier rather than a flat wideband SDR passband. Usable flat bandwidth is roughly **3.5–4.5 MHz**, requiring digital FIR equalization in `sdr-dsp` (via the `fi12xx_m1967d_salvaged` profile) for a flat waterfall.
* **High SAW Insertion Loss & Impedance Sensitivity:** SAW filters exhibit ~15–20 dB insertion loss and high/differential port impedance. Soldering a 50 Ω coaxial cable directly to the SAW output mismatches the filter, distorts passband ripple, and yields microvolt-level signals insufficient to drive an ADC. **A dedicated post-SAW buffer/LNA (~15–20 dB gain) mounted close to the tap is mandatory.**
* **Intercarrier `AF` Output Silence on Broadcast FM:** The `TDA9800T` + `4.5E` ceramic resonator demodulates TV sound via 4.5 MHz intercarrier beat between video and audio carriers. On standard broadcast FM (88–108 MHz), no video carrier exists; therefore, `AF` will generally remain silent during Phase 1 validation. Verification must use slope detection on `CVBS` or DC AGC/CVBS voltage shift.
* **$V_{tune}$ (33 V vs. 5 V-Only) Hardware Destruction Risk:** Some FI12xx-era tuners require an external 30–33 V tuning rail (`< 2 mA`), whereas newer variants integrate an internal DC-DC step-up converter and run strictly from +5 V. Applying 32 V to a 5 V-only tuner will permanently destroy it. Pinout and $V_{tune}$ topology MUST be confirmed on the physical donor PCI card (`SAA7130HL`) before applying power.
* **Switching Ripple on $V_{tune}$:** If external 33 V is required, feeding a boost converter (e.g., MT3608) directly to varicaps injects switching spurs as LO phase noise. At least two series RC low-pass stages (e.g., $1\text{ k}\Omega + 10\,\mu\text{F}$ each) are mandatory.
* **Coarse PLL Step & Phase Noise:** Classic 4-byte I2C TV PLLs step in 50 kHz or 62.5 kHz increments and have modest phase noise compared to modern fractional-N synthesizers. Fine sub-Hertz tuning MUST be performed digitally by `HybridTuningPlanner` + the FPGA's 32-bit NCO inside the SAW passband window.
* **Missing EEPROM on Donor PCI Card:** Visual inspection of the donor `SAA7130HL` PCI board confirms `U3` (EEPROM) is unpopulated; I2C continuity mapping must reference the `U3` pads or `SAA7130HL` pins directly, and bench I2C testing must not be performed with an unpowered `SAA7130HL` attached (its ESD protection diodes clamp `SDA`/`SCL` to ~0.6 V).

---

## 3. ADC, Undersampling & FPGA Limitations

### L4. Rejection of 1-Bit LVDS Delta-Sigma at 45 MHz IF
* **Limitation:** Using an FPGA LVDS differential receiver as a 1-bit comparator at 36 MSPS on a 45 MHz IF signal without a true high-OSR bandpass feedback resonator acts as a 1-bit hard limiter, causing strong-signal capture effects and severe dynamic range degradation on AM/SSB signals.
* **Decision:** OpenStrata explicitly rejects 1-bit LVDS digitization for the 45 MHz IF path and mandates a multi-bit external ADC (reference: 12-bit `AD9226`, >200 MHz analog input bandwidth).

### L5. Noise Folding & Clock Jitter in Bandpass Undersampling
* **Thermal & Out-of-Band Noise Folding:** Bandpass sampling folds broadband noise from every Nyquist zone into the first zone (Vaughan et al., 1991; Shanto, 2026). The `M1967D` SAW filter and post-SAW buffer must suppress out-of-band noise before the ADC input; otherwise, the receiver noise figure degrades roughly by $10\log_{10}(M_{\text{zones}})$ dB.
* **Aperture Jitter Sensitivity:** At $f_{\text{IF}} \approx 45\text{ MHz}$, an internal FPGA PLL with $\sigma_t \approx 150\text{ ps}$ RMS jitter caps theoretical SNR near **27 dB**, completely wasting a 12-bit ADC (~74 dB ideal SQNR). An external crystal oscillator ($\sigma_t < 1\text{–}2\text{ ps}$ RMS) is mandatory to preserve >65 dB SNR.

### L6. iCESugar-Pro v1.3 + Dock & Colorlight i9+ `XC7A50T` Pinout Limits
* **Pinout Verification Gate:** While core SODIMM signals (`P6` 25 MHz clock, `B9`/`A9` iCELink UART, `A11`/`B11`/`A12` RGB LED) are verified from `wuxx/icesugar-pro`, **ExtBoard/Dock PMOD and expansion header pins MUST NOT be guessed**. Every dock pin assignment must be cross-checked against `schematic/iCESugar-Pro-v1.3.pdf` / `schematic/i9plus-extboard.pdf` and physical continuity testing before flashing a bitstream.
* **IO Bank Standards:** User I/Os on both target docks default to `LVCMOS33` (3.3 V). Connecting 5 V signals directly to ECP5, Artix-7, or ESP32-P4 pins will damage the silicon; level shifters or 3.3 V pull-ups are mandatory.
* **ECP5-25F Resource Ceiling:** `LFE5U-25F` provides 24,288 LUT4, 56 EBR (1,008 Kbit), and 28 sysDSP 18×18 slices. Single-channel DDC fits comfortably (<25% LUTs and DSPs), whereas wide multi-channel channelizers or QR-RLS arrays target higher-capacity platforms such as `XC7A50T` (120 `DSP48E1`).

---

## 4. Legal, Regulatory & Licensing Boundaries (See `LEGAL.md` & `LICENSING.md`)

* **Strictly Passive Receive-Only (RX-Only):** OpenStrata is exclusively a passive receiver architecture for lawful academic, scientific, and low-BOM DSP experimentation. It contains **zero** RF transmit (TX) hardware/gateware, power amplifiers, jamming, spoofing, or replay mechanisms.
* **Unintentional Radiator (LO Shielding) Hygiene:** Superheterodyne tuners contain an internal Local Oscillator; keeping the original metal shielding can intact and bonded to ground is mandatory to avoid spurious emissions or interference to nearby equipment.
* **Zero Decryption / Access Bypass:** OpenStrata includes zero cryptographic-breaking or restricted-communication interception features; users are solely responsible for obeying telecommunications secrecy and spectrum laws (**ANATEL** / **Lei nº 9.472/1997** in Brazil, **FCC**, **ETSI**, and **ITU** rules). Full legal terms and liability disclaimers are codified in **[LEGAL.md](../../LEGAL.md)**.
* **Stratified License Discipline:** Core DSP/runtime code is governed by **`MPL-2.0`**, hardware schematics and FPGA RTL by **`CERN-OHL-W-2.0`**, and contracts, core traits, generic drivers, and docs by **`Apache-2.0`** (**[LICENSING.md](../../LICENSING.md)**). Strong-copyleft (`GPL`/`AGPL`) code must never be copied into OpenStrata.
