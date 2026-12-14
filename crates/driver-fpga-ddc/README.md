# `crates/driver-fpga-ddc/` — Layer 3 SystemRDL-Derived DDC Driver `[WIP]`

* **Attributes:** `#![no_std]`, `#![forbid(unsafe_code)]`.
* **Bus Contract:** Generic over `embedded_hal::spi::SpiDevice` (or MMIO register trait on SoCs).
* **Authoritative Contract:** Derived strictly from `spec/ddc_csr.rdl` (no handwritten duplicated offsets).
* **Planned Responsibilities:**
  * Implements `sdr_core::ports::DdcEngine`.
  * Probes `MAGIC_ID` (`"OSTR"`) and `CONTRACT_VER` on initialization, failing loudly on hardware/contract mismatch.
  * Programs 32-bit `NCO_FTW`, `CIC_DECIM`, spectral inversion flag, and reads/clears sticky `ADC_CLIP` and `FIFO_OVF` flags.
  * 100% host-testable via `embedded-hal-mock`.
