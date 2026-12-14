# ADR-0001: Five-Layer Ports & Adapters Architecture

* **Status:** Accepted
* **Date:** 2026-12-13
* **Deciders:** SalatielBM22 (OpenStrata)

## Context

OpenStrata must operate across radically different host environments: a dual-core RISC-V microcontroller running FreeRTOS via ESP-IDF (`ESP32-P4 Rev 1.3`), bare-metal ARM Cortex-M microcontrollers (`STM32`), 64-bit Linux Single-Board Computers (`Orange Pi RV2`, `Orange Pi 6 Plus CIX Sky1`, `Rockchip RK3588`), and desktop/CI simulators — while also swapping RF tuners, FPGA families, and DSP demodulation chains without rewriting core logic.

Ad-hoc embedded projects typically couple vendor SDK headers (`esp-idf`, `stm32-hal`, `spidev`) directly into drivers and DSP loops, producing untestable codebases and `#[cfg]` spaghetti.

## Decision

Adopt a strict **5-Layer Ports & Adapters Architecture** (*Write Core Once, Adapt Everywhere*, Cockburn 2005), decomposing modules around likely-to-change secrets (Parnas 1972) with deep, cohesive interfaces (Ousterhout 2018):

1. **Layer 0 & 1 (`crates/sdr-core`):** Pure `no_std`, `#![forbid(unsafe_code)]` canonical vocabulary, validated newtypes, `#[non_exhaustive]` errors, wire codecs (`VITA-49.2`, `Postcard`), and port traits (`RfFrontend`, `DdcEngine`, `IqStreamSource`, `SignalStage`).
2. **Layer 2 (`crates/sdr-dsp`):** Allocation-free, `no_std`, `#![forbid(unsafe_code)]` composable DSP blocks implementing `SignalStage<In, Out>`.
3. **Layer 3 (`crates/driver-*`):** Portable hardware drivers written strictly against `embedded-hal` 1.0 traits and SystemRDL-generated CSR definitions.
4. **Layer 4 (`targets/*`):** Thin platform adapter crates binding Layer 0–3 to ESP-IDF, Embassy/RTIC, Linux (`linux-embedded-hal` + `FutureSDR`), or host mocks.

## Consequences

* **Positive:** 100% of DSP kernels and hardware drivers compile and pass unit, property, and oracle tests on any host machine in seconds without flashing hardware or downloading ESP-IDF. Swapping MCUs or SBCs requires implementing only a thin Layer 4 adapter.
* **Negative:** Requires upfront discipline to define clean traits and avoid reaching directly into SDK globals from inside drivers.
* **Mitigation:** Enforce dependency direction via Cargo workspace boundaries and keep `targets/esp32p4-idf` excluded from the default host Cargo workspace.
