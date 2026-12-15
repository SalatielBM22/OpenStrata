# OpenStrata `[WIP, Work In Progress]`

> **Status:** `[WIP, Work In Progress]` — Architecture, contracts, engineering invariants, advanced DSP research, hardware dossiers, and scoping literature review phase. **No implementation code is committed yet.** All subsystems are governed by contract-first specifications and five mandatory engineering gates before RTL or firmware authoring begins.
>
> **Legal & Regulatory Scope:** **Strictly Passive Receive-Only (RX-Only)** for lawful academic, scientific, and low-BOM DSP research. Zero transmit (TX), jamming, spoofing, or decryption capabilities. See **[LEGAL.md](LEGAL.md)** before using or modifying this repository.

**OpenStrata** is a portable, contract-first, hybrid Software-Defined Radio (SDR) platform architecture designed to decouple **RF front-ends** (direct HF sampling, superheterodyne IF tuners, Low-IF RFICs, Zero-IF quadrature front-ends, or external IQ streams), **multi-vendor FPGA digital down-conversion (DDC)**, **host/MCU real-time DSP kernels**, and **network/UI transports** behind strict, machine-checkable interfaces.

Its reference low-BOM bring-up pairs a salvaged superheterodyne TV can tuner (FI12xx-class, `EPCOS M1967D` SAW + `TDA9800T`, ~41.25–45.75 MHz IF) and an external high-speed ADC with:

* **Primary FPGA Target:** **Muse Lab iCESugar-Pro v1.3** (`Lattice ECP5 LFE5U-25F-6BG256C`, SODIMM + Dock/ExtBoard) using a 100% open-source synthesis and verification toolchain (`Yosys` + `nextpnr-ecp5` + `Project Trellis` + `Verilator` + `SymbiYosys`).
* **High-Capacity Portable FPGA Target:** **Muse Lab Colorlight i9+ v6.1 + Ext-Board** (`AMD/Xilinx Artix-7 XC7A50T-1FGG484`, 120 `DSP48E1`, 2,700 Kbit BRAM, 2× Gigabit RGMII PHYs, CH347 USB-C JTAG) supporting both **openXC7** (`Yosys` + `nextpnr-xilinx`) and **AMD Vivado**.
* **Primary MCU Target:** **ESP32-P4 Rev 1.3** (360 MHz dual-core RV32IMAFC) via **ESP-IDF** (`esp-rs/esp-idf`, `CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y`), isolated strictly behind thin platform adapters because bare-metal `esp-hal` dropped support for pre-v3.0 silicon.
* **Additional Portability Targets (Configured Templates):**
  * **RF Front-Ends:** Direct HF Sampling (`0–30 MHz`), Low-IF RFICs (`R820T2`/`R860`), Zero-IF Quadrature (`Tayloe QSD`/`AD9361`), and External IQ streams (`VITA-49.2`/`SoapySDR`).
  * **FPGAs:** Sipeed Tang Primer 25K (`Gowin GW5A-LV25MG121`), generic AMD/Xilinx 7-Series/Zynq, Intel/Altera Cyclone V/10.
  * **Hosts / MCUs / SBCs:** STM32H7/G4/U5 (`embassy-stm32` / RTIC), Linux SBCs (Orange Pi RV2 RISC-V, Orange Pi 6 Plus CIX Sky1 ARMv9, Rockchip RK3588 via `linux-embedded-hal` + `FutureSDR`), and Host Simulation (`embedded-hal-mock` + Verilator/Cocotb).

---

## Core Design Philosophy

1. **Write Core Once, Adapt Everywhere (Ports & Adapters):** Zero `esp-idf-*`, `stm32*`, `libc`, vendor-specific FPGA primitives (`EHXPLLL`, `rPLL`, `DSP48E1`, `MMCME2_ADV`), or receiver-specific tuner math inside core DSP crates or core RTL.
2. **Contract-First Boundaries:** Every hardware/software boundary has a single authoritative artifact:
   * FPGA Register Map $\to$ **SystemRDL 2.0** (`spec/ddc_csr.rdl`) compiled via `PeakRDL`.
   * Intra-FPGA DSP Datapath $\to$ **ARM AMBA AXI4-Stream** (`IHI 0051B`), combining **Amaranth HDL (Python)** generators for math-driven parameterized DSP datapaths with pure **SystemVerilog** shells, CDC/RDC, and formal boundaries (`ADR-0007`).
   * RF Front-End Capabilities & Calibration $\to$ Declarative **Front-End Profile** (`spec/frontend-profile-schema.md`) + `HybridTuningPlanner`.
   * Portable Bus Drivers $\to$ **`embedded-hal` 1.0** (`I2c`, `SpiDevice`, `Pwm`).
   * I/Q Network Stream $\to$ **ANSI/VITA 49.2-2017** (`vita49`).
   * Control Plane $\to$ Deterministic `no_std` binary schema (`postcard`).
3. **Modern Scientific DSP & Metrological Rigor:** Covers Filip (2016) Improved Remez, Householder-QR WLS/IRLS/PCLS, strictly PD minimum-phase spectral factorization (Olivier–Barnard + Orchard–Willson / Mian–Nainer / Pei–Lin), IFIR/FRM/Iterated FFA/Sparse/MCM filters, Vesma–Saramäki Modified & Transposed Farrow ASRC, QR-RLS & SR-KF/SR-UKF tracking, MVDR/LCMV/Root-MUSIC/TLS-ESPRIT DOA, invertible NSGT/SST/SWT time-frequency analysis, and Ephraim–Malah MMSE-LSA enhancement — all gated by `0 LSB` RTL verification against `>128-bit` quantized-input oracles and BMOA (`<B, M, O>`) attribution.
4. **Anti-Bloat Modularity:** Strict file-size budgets (150–400 LOC target; mandatory split review above 600–800 LOC), deep modules (Ousterhout), information hiding along change axes (Parnas), and one ubiquitous vocabulary (Evans).

---

## Repository Topology

```text
OpenStrata/
├── README.md                                       # Project entry point [WIP]
├── LEGAL.md                                        # Regulatory scope, RX-only boundary & liability notice
├── LICENSING.md                                    # Stratified licensing policy (MPL-2.0 / CERN-OHL-W-2.0 / Apache-2.0)
├── REUSE.toml                                      # Machine-readable SPDX mapping per path
├── CONTRIBUTING.md                                 # Engineering gates, file budgets, contract workflow
├── LICENSE-APACHE                                  # Apache-2.0 text for contracts, generic crates & docs
├── docs/
│   ├── architecture/
│   │   ├── overview.md                             # 5-layer architecture, DSP/RTL split, DMA/RTOS model
│   │   ├── variants-and-invariants.md              # Explicit system invariants & variation axes
│   │   ├── limitations-and-risks.md                # Physical, silicon, RF, legal, and ecosystem limitations
│   │   ├── contracts-and-interfaces.md             # Contract-first boundaries & API design rules
│   │   └── glossary.md                             # Ubiquitous language, physical units & error taxonomy
│   ├── dsp/
│   │   └── advanced-dsp-research.md                # Modern FIR/phase, Farrow/ASRC/CS, adaptive/Kalman/DOA, TF/wavelets
│   ├── adr/
│   │   ├── 0001-ports-and-adapters-five-layer-architecture.md
│   │   ├── 0002-esp32p4-rev13-esp-idf-boundary.md
│   │   ├── 0003-fpga-axi4s-systemrdl-fusesoc-portability.md
│   │   ├── 0004-bandpass-undersampling-and-external-adc-clocking.md
│   │   ├── 0005-modern-dsp-architecture-and-physics-vs-inference-boundary.md
│   │   ├── 0006-receiver-agnostic-frontend-abstraction-and-hybrid-tuning.md
│   │   └── 0007-hybrid-amaranth-systemverilog-gateware.md
│   ├── literature/
│   │   └── literature-review.md                    # Scoping review (arXiv, IEEE/ACM, Lacuna, CAPES/SBrT)
│   └── references/
│       ├── bibliography.md                         # Complete verified national & international bibliography
│       ├── boards-and-hardware-docs.md             # iCESugar-Pro v1.3, Colorlight i9+ XC7A50T, ESP32-P4 v1.3, SBCs, RF AFE
│       └── languages-and-toolchains.md             # Rust, SystemVerilog, Amaranth, SystemRDL, FuseSoC, openXC7, verification
├── spec/                                           # [Apache-2.0] Single source of truth contracts (SystemRDL, profiles, wire)
├── hardware/                                       # [CERN-OHL-W-2.0] Schematics, BOM, bench RF characterization logs
├── rtl/                                            # [CERN-OHL-W-2.0] Multi-vendor gateware (SystemVerilog + Amaranth)
│   ├── core/                                       # Vendor-neutral AXI4-Stream DDC core (Amaranth DSP + SystemVerilog CDC/top)
│   ├── bridges/                                    # SystemVerilog SPI-to-CSR and AXI4-Lite-to-CSR adapters
│   └── targets/
│       ├── lattice_icesugar_pro_v1_3_dock/         # Primary target: iCESugar-Pro v1.3 + Dock (LFE5U-25F)
│       ├── xilinx_colorlight_i9plus_xc7a50t/       # High-capacity target: Colorlight i9+ v6.1 + Ext-Board (XC7A50T)
│       ├── gowin_tang_primer_25k/                  # Template: Sipeed Tang Primer 25K (GW5A-25)
│       ├── xilinx_7series/                         # Generic template: AMD/Xilinx Artix-7 / Zynq-7000
│       └── altera_cyclone/                         # Template: Intel/Altera Cyclone V / 10
├── sim/                                            # Verification & golden models
│   ├── cocotb/                                     # [MPL-2.0] Co-simulation scoreboards (Verilator + Cocotb + Amaranth sim)
│   ├── formal/                                     # [CERN-OHL-W-2.0] SVA & SymbiYosys (.sby) formal proofs
│   └── oracles/                                    # [MPL-2.0] >128-bit golden models & quantized manifests (mpmath / Julia)
├── crates/                                         # Portable no_std Rust workspace
│   ├── sdr-core/                                   # [Apache-2.0] Layer 0+1: types, errors, RfFrontend, HybridTuningPlanner
│   ├── sdr-dsp/                                    # [MPL-2.0] Layer 2: SignalStage pipeline, PassbandEqualizer, modern DSP
│   ├── driver-tuner-fi12xx/                        # [Apache-2.0] Layer 3 (Profile #1): Low-BOM FI12xx I2C PLL + AGC driver
│   ├── frontend-direct-hf/                         # [Apache-2.0] Layer 3 (Profile #2): Direct HF Sampling (0–30 MHz)
│   ├── frontend-r820t/                             # [Apache-2.0] Layer 3 (Profile #3): Low-IF R820T2/R860 RFIC template
│   ├── frontend-zero-if-iq/                        # [Apache-2.0] Layer 3 (Profile #4): Direct-conversion Zero-IF quadrature
│   └── driver-fpga-ddc/                            # [Apache-2.0] Layer 3: SystemRDL-derived CSR driver (embedded-hal 1.0)
├── targets/                                        # [MPL-2.0] Layer 4 thin platform adapters
│   ├── esp32p4-idf/                                # Primary MCU adapter (ESP-IDF, Rev 1.3 support)
│   ├── linux-sbc/                                  # Orange Pi RV2 / 6 Plus CIX / RK3588 adapter
│   ├── stm32-embassy/                              # Bare-metal STM32H7/G4/U5 template
│   └── host-sim/                                   # Host bench/CI runner (mock HAL + Verilator pipe)
└── .github/                                        # Planned CI verification gates (including SPDX/REUSE check)
```

---

## Documentation Index

| Document | Purpose |
| :--- | :--- |
| [Legal & Regulatory Notice](LEGAL.md) | Lawful low-BOM academic scope, RX-only boundary, ANATEL/ITU context & liability disclaimer |
| [Stratified Licensing Policy](LICENSING.md) | Exact `MPL-2.0`, `CERN-OHL-W-2.0`, and `Apache-2.0` boundary rules & SPDX conventions |
| [Architecture Overview](docs/architecture/overview.md) | 5-layer topology, RF/FPGA/MCU partitioning, DMA coherency, algorithm swapping |
| [Variants & Invariants](docs/architecture/variants-and-invariants.md) | Hard non-negotiable invariants vs. explicit variation axes |
| [Limitations & Risks](docs/architecture/limitations-and-risks.md) | Silicon, analog front-end, timing, jitter, legal, and ecosystem constraints |
| [Contracts & Interfaces](docs/architecture/contracts-and-interfaces.md) | Boundary authority, SystemRDL/AXI4-S/VITA-49/Postcard/Frontend contracts |
| [Ubiquitous Glossary](docs/architecture/glossary.md) | Canonical vocabulary, SI units, fixed-point formats, error semantics |
| [Advanced & Modern DSP Research](docs/dsp/advanced-dsp-research.md) | FIR/phase synthesis, Farrow/ASRC/GPR/CS, QR-RLS/Kalman/DOA, TF/wavelets/MMSE-LSA |
| [Hybrid Amaranth + SystemVerilog Gateware (`ADR-0007`)](docs/adr/0007-hybrid-amaranth-systemverilog-gateware.md) | Amaranth parameterized DSP datapaths under pure SystemVerilog silicon shells & CDC |
| [Literature Review](docs/literature/literature-review.md) | Scoping review across arXiv, IEEE/ACM, IEICE/Lacuna, and CAPES/BDTD/SBrT |
| [Complete Bibliography](docs/references/bibliography.md) | Verified international, Brazilian national, and normative references |
| [Boards & Hardware Dossier](docs/references/boards-and-hardware-docs.md) | Datasheets, pinouts, schematics, and bring-up checklists for every board |
| [Languages & Toolchains](docs/references/languages-and-toolchains.md) | Language standards, Amaranth/SystemVerilog EDA flows (`OSS CAD`, `openXC7`, Vivado), crates, formal tools |

---

## Legal & Liability Summary

OpenStrata is provided strictly **"AS IS"** for lawful educational, scientific, and experimental low-BOM DSP study. It is a **passive receive-only (RX-only)** architecture with zero RF transmission, jamming, spoofing, or decryption functionality. Users are solely responsible for complying with local telecommunications and privacy regulations (including **ANATEL** and **Lei nº 9.472/1997** in Brazil, **FCC**, and **ETSI** rules). The author and maintainers assume zero liability for third-party hardware builds, modifications, or unlawful misuse. Full details in **[LEGAL.md](LEGAL.md)**.

---

## Stratified Licensing

OpenStrata uses a stratified licensing model governed by **[LICENSING.md](LICENSING.md)** and **[REUSE.toml](REUSE.toml)**:

* **`MPL-2.0`** (*Mozilla Public License 2.0*): Core real-time DSP engine (`crates/sdr-dsp/`), platform runtime adapters (`targets/*`), and verification testbenches/oracles (`sim/cocotb/`, `sim/oracles/`).
* **`CERN-OHL-W-2.0`** (*CERN Open Hardware Licence v2 — Weakly Reciprocal*): Multi-vendor FPGA gateware (`rtl/` — both SystemVerilog and Amaranth generators), hardware schematics/PCB/BOM (`hardware/`), and formal hardware proofs (`sim/formal/`).
* **`Apache-2.0`** (*Apache License 2.0*, [LICENSE-APACHE](LICENSE-APACHE)): Authoritative contracts and wire/CSR schemas (`spec/`), core vocabulary and traits (`crates/sdr-core/`), portable generic hardware drivers (`crates/driver-*`, `crates/frontend-*`), and documentation (`docs/`).

Unless explicitly stated otherwise in a file's SPDX header, any contribution submitted to OpenStrata is licensed under the applicable license for its target directory in `REUSE.toml`.
