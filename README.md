# OpenStrata `[WIP, Work In Progress]`

> **Status: `[WIP, Work In Progress]` — Phase 0 (Architecture, Contracts, Literature Review & Repository Skeleton).**
> No functional RTL, firmware, or DSP implementation code has been committed yet. Every boundary, invariant, physical limit, and literature reference is being locked first under a strict **Contract-First** and **Research-First** engineering discipline.

**OpenStrata** is a vendor-agnostic, modular **hybrid Software-Defined Radio (SDR)** architecture combining:

1. **Superheterodyne RF/IF Front-End:** Reclaimed analog TV/VHF/UHF can tuner (`~48–860 MHz`, `EPCOS M1967D` IF SAW filter `41.25–45.75 MHz`, `TDA9800T`, external AGC control) + low-jitter bandpass-sampling ADC (`AD9226`, 12-bit, 65 MSPS, 750 MHz FPBW).
2. **Portable Multi-FPGA Digital Down-Converter (DDC):** Vendor-neutral SystemVerilog core (`AXI4-Stream` datapath + `SystemRDL 2.0` CSR contract) with **Muse Lab iCESugar-Pro v1.3 + Dock (`Lattice LFE5U-25F-6BG256C`)** as the initial reference FPGA target, plus structural target templates for **Gowin Tang Primer 25K (`GW5A-LV25MG121`)**, **AMD/Xilinx 7-Series**, and **Intel/Altera Cyclone**.
3. **Portable `no_std` Rust DSP Kernel & Multi-Platform Adapters:** Zero-allocation, `#![forbid(unsafe_code)]` composable DSP core and `embedded-hal` 1.0 drivers decoupled from silicon and OS.
   - **Initial MCU Target:** **ESP32-P4 (Silicon Rev 1.3)** via **ESP-IDF** (`esp-idf-hal` / `esp-idf-svc` with `CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y`), explicitly isolating Espressif SDK dependencies because bare-metal `esp-hal` dropped pre-v3.0 ESP32-P4 silicon support.
   - **Portable Compute Targets:** STM32 (Embassy/RTIC), Linux SBCs (**Orange Pi RV2**, **Orange Pi 6 Plus / CIX Sky1**, **Rockchip RK3588** via `linux-embedded-hal` + `FutureSDR`), and Host/CI simulators.

---

## Architecture at a Glance (Write Core Once, Adapt Everywhere)

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ Layer 4 — Platform Adapters & Apps (ONLY layer aware of OS / Vendor SDK)│
│           esp32p4-idf (Rev 1.3) | linux-sbc | stm32-embassy | host-sim  │
├─────────────────────────────────────────────────────────────────────────┤
│ Layer 3 — Portable Hardware Drivers (no_std, embedded-hal 1.0)          │
│           driver-tuner-fi12xx (I2C/AGC) | driver-fpga-ddc (CSR/SPI)     │
├─────────────────────────────────────────────────────────────────────────┤
│ Layer 2 — Modular DSP Kernel (no_std, #![forbid(unsafe_code)])          │
│           Swappable SignalStage pipeline (VSB EQ, Filters, Demods, FFT) │
├─────────────────────────────────────────────────────────────────────────┤
│ Layer 1 — Ports & Capability Contracts (no_std)                         │
│           RfFrontend | DdcEngine | IqStreamSource | ControlBus          │
├─────────────────────────────────────────────────────────────────────────┤
│ Layer 0 — Ubiquitous Vocabulary & Wire Protocols (no_std)               │
│           Strong Newtypes (Hz, dB, Qm.n) | ANSI/VITA 49.2 | Postcard    │
└─────────────────────────────────────────────────────────────────────────┘
```

```text
[RF Antenna] -> [Can Tuner FI12xx + Manual AGC] -> [SAW M1967D 41.25–45.75 MHz]
      -> [Post-SAW IF Buffer] -> [AD9226 12-bit @ 36 MSPS (Dedicated XO)]
      -> [FPGA DDC Core (AXI4-Stream: NCO -> CIC -> Comp FIR -> Gray FIFO)]
      -> [SPI / I2S / PARLIO / UIO-DMA] -> [ESP32-P4 Rev 1.3 / STM32 / Linux SBC]
      -> [Modular Rust DSP + VITA-49.2 / Audio-over-IP / WebSDR]
```

---

## Documentation Index

| Document | Scope |
| :--- | :--- |
| [`docs/architecture.md`](docs/architecture.md) | 5-layer Ports & Adapters design, RF/IF bandpass sampling plan, FPGA DDC pipeline, multi-target isolation, and module size budgets. |
| [`docs/variants-and-invariants.md`](docs/variants-and-invariants.md) | Formal system invariants (DSP, RTL, Systems/DMA, Contracts) vs. controlled axes of variation and Mandatory Gates G1–G5. |
| [`docs/limitations.md`](docs/limitations.md) | Explicit physical, silicon, RF, ADC, FPGA, and verification limitations and known hazards. |
| [`docs/glossary.md`](docs/glossary.md) | Ubiquitous Language, physical units, API naming rules, error taxonomy, and Hyrum's Law guidelines. |
| [`docs/contracts/boundary-contracts.md`](docs/contracts/boundary-contracts.md) | Authoritative Contract-First boundary specs (SystemRDL 2.0, AXI4-Stream, I/Q framing, VITA-49.2, Rust traits). |
| [`docs/literature-review.md`](docs/literature-review.md) | Reproducible scoping literature review (IEEE, arXiv, Lacuna, CAPES / SBrT / Brazilian universities). |
| [`docs/references.md`](docs/references.md) | Complete verified bibliography (standards, international/arXiv papers, national CAPES/SBrT works, official manuals). |
| [`docs/hardware/boards-and-silicon.md`](docs/hardware/boards-and-silicon.md) | Reference dossier for iCESugar-Pro v1.3 + Dock, ESP32-P4 Rev 1.3, Can Tuner/SAW/AD9226, and secondary boards. |
| [`docs/toolchains/languages-and-tooling.md`](docs/toolchains/languages-and-tooling.md) | Language subsets, crates, EDA/simulation/formal flows, and verification toolchains. |
| [`docs/adr/`](docs/adr/) | Architecture Decision Records (ADRs 0001–0004). |

---

## Repository Skeleton

```text
OpenStrata/
├── docs/                  # Architecture, ADRs, Variants/Invariants, Limitations, Lit Review, References
├── spec/                  # Authoritative machine-checkable contracts (SystemRDL 2.0, schemas)
├── hardware/              # Analog schematics (post-SAW buffer, Vtune RC filter, I2C shift) & BOM
├── rtl/
│   ├── core/              # 100% vendor-neutral SystemVerilog (AXI4-Stream DDC + Gray CDC FIFO)
│   ├── bridges/           # Bus-to-CSR adapters (SPI, AXI4-Lite, APB, Wishbone)
│   └── targets/           # Thin vendor wrappers & constraints:
│       ├── lattice_icesugar_pro_v13_dock/   # [PRIMARY] Muse Lab iCESugar-Pro v1.3 + Dock (LFE5U-25F)
│       ├── gowin_tang_primer25k/            # [TEMPLATE] Sipeed Tang Primer 25K (GW5A-LV25MG121)
│       ├── xilinx_7series/                  # [TEMPLATE] AMD/Xilinx Artix-7 / Zynq-7000
│       └── altera_cyclone/                  # [TEMPLATE] Intel/Altera Cyclone IV/V/10
├── sim/                   # Cocotb 0-LSB scoreboards, SymbiYosys formal (.sby), >128-bit oracle scripts
├── crates/                # Pure no_std Rust workspace (host-testable, zero vendor SDK leakage)
│   ├── sdr-core/          # Layer 0+1: Vocabulary, Errors, Traits, VITA-49.2 / Postcard codecs
│   ├── sdr-dsp/           # Layer 2: SignalStage, VSB Equalizer, Demodulators, FFT/Waterfall
│   ├── driver-tuner-fi12xx/ # Layer 3: I2C PLL & AGC driver (embedded-hal 1.0)
│   └── driver-fpga-ddc/   # Layer 3: Generated/typed CSR driver (embedded-hal 1.0)
└── targets/               # Thin platform adapters (isolated build manifests)
    ├── esp32p4-idf/       # [PRIMARY MCU] ESP32-P4 Rev 1.3 via ESP-IDF (REV_LESS_V3=y)
    ├── linux-sbc/         # [TEMPLATE] Orange Pi RV2 / Orange Pi 6 Plus CIX / Rockchip RK
    ├── stm32-embassy/     # [TEMPLATE] STM32 H7/G4/U5 bare-metal (Embassy / RTIC)
    └── host-sim/          # [TEMPLATE] Host CLI, offline I/Q runner, Verilator/Cocotb bridge
```

---

## License

Dual-licensed under either of:

- **MIT License** ([`LICENSE-MIT`](LICENSE-MIT))
- **Apache License, Version 2.0** ([`LICENSE-APACHE`](LICENSE-APACHE))

at your option.
