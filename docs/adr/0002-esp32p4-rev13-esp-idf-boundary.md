# ADR-0002: ESP32-P4 Revision 1.3 Support via Isolated ESP-IDF Adapter

* **Status:** Accepted
* **Date:** 2026-12-13
* **Deciders:** SalatielBM22 (OpenStrata)

## Context

The project's primary microcontroller development board is equipped with an **ESP32-P4 Revision 1.3** SoC (360 MHz dual-core RV32IMAFC). The bare-metal `esp-hal` ecosystem dropped support for ESP32-P4 silicon revisions earlier than v3.0 (`P4X`), making `esp-hal` unusable on Rev 1.3 hardware.

Meanwhile, Espressif's **ESP-IDF** (v5.5.x and v6.x) continues to support Rev 1.3 silicon via `CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y`, and the Rust `esp-rs/esp-idf` monorepo (`esp-idf-sys`, `esp-idf-hal`, `esp-idf-svc`) exposes both `embedded-hal` 1.0 traits and raw ESP-IDF C bindings for `riscv32imafc-esp-espidf` (including the ESP32-P4 Ethernet MAC driver fixed in `esp-rs/esp-idf#621`).

## Decision

1. Implement the primary ESP32-P4 target (`targets/esp32p4-idf/`) on top of **ESP-IDF** via `esp-rs/esp-idf`, pinning `CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y`, `CONFIG_ESP32P4_REV_MIN_1=y`, and `CONFIG_ESP32P4_REV_MIN_FULL=1` in `sdkconfig.defaults`.
2. Strictly confine all `esp-idf-*` dependencies and any `unsafe` `esp_idf_hal::sys` calls (e.g., `PARLIO RX` / custom GDMA descriptor rings) inside `targets/esp32p4-idf/`.
3. Keep `targets/esp32p4-idf/` as a standalone Cargo package referencing `../../crates/*` via relative paths so host/CI builds never require the ESP-IDF toolchain.
4. Pin the hard real-time DSP consumer loop (`no_alloc`, SPSC `bbq2`) to **Core 1** and isolate Ethernet PoE / Wi-Fi 6 / VITA-49.2 networking on **Core 0**, enforcing 64-byte cache-line alignment and explicit cache invalidation on GDMA RX buffers.

## Consequences

* **Positive:** Full access to mature ESP32-P4 Rev 1.3 drivers (Ethernet PoE MAC, Wi-Fi 6 companion/hosted, I2C, SPI, I2S, PARLIO, GDMA) without locking the rest of OpenStrata to Espressif or ESP-IDF.
* **Negative:** `esp-rs/esp-idf` is community-maintained and may lag upstream ESP-IDF releases or omit safe wrappers for newer P4 peripherals like `PARLIO`.
* **Mitigation:** Wrap missing ESP-IDF C peripherals behind narrow, Miri/audit-reviewed adapters implementing `sdr-core::ports::IqStreamSource`, and maintain parallel Layer 4 templates for STM32 and Linux SBCs.
