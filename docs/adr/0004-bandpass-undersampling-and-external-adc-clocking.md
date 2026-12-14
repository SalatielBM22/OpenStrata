# ADR-0004: Bandpass Undersampling and Dedicated External Clocking for 45 MHz IF

* **Status:** Accepted
* **Date:** 2026-12-13
* **Deciders:** SalatielBM22 (OpenStrata)

## Context

The salvaged FI12xx-class TV can tuner outputs an analog Intermediate Frequency (IF) filtered by an `EPCOS M1967D` SAW filter spanning roughly **41.25–45.75 MHz** (~4.5 MHz usable passband within a 6 MHz channel). Three digitization options were evaluated:

1. Sampling directly above Nyquist ($f_s \ge 100\text{ MSPS}$), which increases ADC cost, board signal-integrity difficulty, and FPGA DSP clock pressure.
2. Using an FPGA LVDS differential receiver as a 1-bit comparator / pseudo-$\Delta\Sigma$ ADC at 36 MSPS.
3. Using a moderate-cost 12-bit parallel CMOS ADC with high analog input bandwidth (reference: **AD9226**, 65 MSPS, >200 MHz analog bandwidth) in **bandpass undersampling** mode (Vaughan et al., 1991).

## Decision

1. **Adopt Bandpass Undersampling (Option 3):** Sample the ~41.25–45.75 MHz IF at **$f_s = 36\text{ MSPS}$** (or $40\text{ MSPS}$ alternative), placing the entire SAW passband inside the **3rd Nyquist Zone** ($[36, 54]\text{ MHz}$ for $f_s = 36\text{ MHz}$), where it folds upright (non-inverted, $k = 3$ odd) cleanly to **$[5.25, 9.75]\text{ MHz}$** in the first Nyquist zone.
2. **Reject 1-Bit LVDS Digitization at 45 MHz IF:** Without a high-OSR bandpass analog feedback resonator, a 36 MSPS 1-bit comparator acts as a hard limiter with poor AM/SSB dynamic range and strong-signal capture.
3. **Mandate Dedicated Low-Jitter Crystal Oscillator Clocking:** Do **not** drive the ADC clock from an internal FPGA PLL (`EHXPLLL` / `rPLL`). A dedicated low-jitter crystal oscillator (36 MHz or 40 MHz) feeds the ADC clock input and an ECP5 dedicated clock pin in parallel, keeping aperture jitter SNR degradation well below the 12-bit quantization floor.
4. **Mandate Post-SAW Buffer/LNA:** Insert a ~15–20 dB RF buffer/amplifier between the `M1967D` SAW output and the coaxial feed to the ADC module to compensate for SAW insertion loss and preserve impedance matching.

## Consequences

* **Positive:** Achieves true multi-bit superheterodyne SDR dynamic range at modest clock speeds (36–40 MHz) that close STA timing effortlessly on Lattice ECP5-25F and Gowin GW5A-25.
* **Negative:** Requires external ADC breakout, crystal oscillator, and a compact analog post-SAW buffer PCB/perfboard stage, plus careful out-of-band noise rejection prior to sampling.
* **Mitigation:** Document exact Friis noise-figure/IIP3 cascade and post-SAW buffer schematic under `hardware/` before Phase 2 assembly, while Phase 1 validates tuner I2C control and `CVBS`/AGC response directly on ESP32-P4.
