# `crates/driver-tuner-fi12xx/` — Layer 3 Portable Tuner Driver `[WIP]`

* **Attributes:** `#![no_std]`, `#![forbid(unsafe_code)]`.
* **Bus Contract:** Generic over `embedded_hal::i2c::I2c` (7-bit addresses `0x60..=0x63`) and optional `embedded_hal::pwm::SetDutyCycle` / DAC trait for RF AGC control.
* **Planned Responsibilities:**
  * Implements `sdr_core::ports::RfFrontend`.
  * Computes 15-bit PLL divider $N = (f_{\text{RF}} + f_{\text{IF}}) / f_{\text{step}}$, band-switch byte (VHF-Low / VHF-High / UHF), and charge-pump control byte.
  * Parses PLL lock-detect status bit from untrusted I2C reads at the boundary.
  * 100% host-testable via `embedded-hal-mock`.
