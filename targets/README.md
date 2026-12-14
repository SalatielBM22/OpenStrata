# `targets/` — Layer 4 Thin Platform Adapters `[WIP]`

* **License:** `MPL-2.0` (`LICENSING.md` / `REUSE.toml`).

Platform adapters bind the target-agnostic core (`crates/*`) to specific silicon SDKs, operating systems, DMA engines, and network stacks. **Zero DSP algorithm or tuner-protocol duplication is allowed here.**

| Target | Host Silicon / OS | Status |
| :--- | :--- | :--- |
| [`esp32p4-idf/`](esp32p4-idf/README.md) | **ESP32-P4 Rev 1.3** (360 MHz RV32IMAFC, ESP-IDF v5.5/v6.x) | Primary MCU Target |
| [`linux-sbc/`](linux-sbc/README.md) | **Orange Pi RV2**, **Orange Pi 6 Plus (CIX Sky1)**, **Rockchip RK3588** | Portable Linux SBC Target |
| [`stm32-embassy/`](stm32-embassy/README.md) | **STM32H7 / G4 / U5** (`embassy-stm32` / RTIC) | Portable Bare-Metal Template |
| [`host-sim/`](host-sim/README.md) | **x86-64 / ARM64 Desktop & CI** (`embedded-hal-mock` + Verilator pipe) | Verification & Bench Harness |
