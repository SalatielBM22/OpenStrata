# Portable Target — Linux SBCs (`Orange Pi RV2`, `Orange Pi 6 Plus`, `Rockchip RK3588`) `[WIP]`

* **Control Bus:** `linux-embedded-hal` 0.4 (`I2cdev` on `/dev/i2c-*`, `SpidevDevice` on `/dev/spidev*`, `gpiod`) driving `driver-tuner-fi12xx` and `driver-fpga-ddc` verbatim.
* **High-Rate I/Q Path:** `spidev` DMA, Linux IIO (`libiio`), UIO/DMA-BUF, or Gigabit/2.5G Ethernet VITA-49.2 ingress into `rtrb`.
* **DSP Runtime:** Generic adapter wrapping any `crates/sdr-dsp` `SignalStage` into a `FutureSDR` async `Block` (Volz, Koch & Bloessl, 2023) for multi-core execution on RISC-V (`RV64GCB + RVV 1.0`) and ARM64 (`ARMv9` / `Cortex-A76`).
