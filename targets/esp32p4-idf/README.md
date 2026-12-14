# Primary MCU Target — ESP32-P4 Revision 1.3 (`esp-rs/esp-idf`) `[WIP]`

> **Critical Silicon Constraint (ADR-0002):** Bare-metal `esp-hal` dropped support for ESP32-P4 revisions `< v3.0`. This adapter intentionally builds against **ESP-IDF** (`riscv32imafc-esp-espidf`) and is excluded from the default host Cargo workspace so host CI never needs the ESP-IDF toolchain.

## Required `sdkconfig.defaults` Baseline (Rev 1.3 Silicon)
```ini
CONFIG_IDF_TARGET="esp32p4"
CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y
CONFIG_ESP32P4_REV_MIN_1=y
CONFIG_ESP32P4_REV_MIN_FULL=1
```

## Planned Adapter Responsibilities
* Bind `esp-idf-hal` (`embedded-hal` 1.0) I2C/SPI/PWM peripherals to `driver-tuner-fi12xx` and `driver-fpga-ddc`.
* Encapsulate thin, audited `unsafe` `esp_idf_hal::sys` GDMA / `PARLIO RX` (or I2S/SPI) bindings behind `sdr_core::ports::IqStreamSource`, enforcing **64-byte cache-line alignment** and pre/post-DMA cache invalidation.
* Partition FreeRTOS execution: **Core 1** runs the `no_alloc` DSP consumer over `bbq2`; **Core 0** runs ESP-IDF Ethernet PoE / Wi-Fi 6, VITA-49.2 UDP streaming, and Postcard control server.
* Track `esp-rs/esp-idf` Ethernet MAC fix (`esp-rs/esp-idf#621` / commit `9b8b65d`).
