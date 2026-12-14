# Portable Target Template — Bare-Metal STM32 (`STM32H7` / `G4` / `U5`) `[WIP]`

* **Control Bus:** `embassy-stm32` (implementing `embedded-hal` 1.0) driving `driver-tuner-fi12xx` and `driver-fpga-ddc`.
* **Real-Time Concurrency:** **RTIC** (Stack Resource Policy priority ceilings) or **Embassy** with DSP strictly pinned to a dedicated high-priority interrupt executor (never starved by cooperative USB/Ethernet tasks).
* **DMA Coherency:** Place SPI/SAI/FMC DMA ping-pong buffers in DTCM/non-cacheable MPU regions or align to **32-byte** Cortex-M7 D-Cache lines with explicit `Clean`/`Invalidate` + `DSB`.
