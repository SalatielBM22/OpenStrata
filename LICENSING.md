# OpenStrata Stratified Licensing Policy (`LICENSING.md`)

> **Status:** `[WIP, Work In Progress]` — Authoritative Repository Licensing Map

OpenStrata uses a **stratified weak-reciprocal + permissive licensing model** aligned with FSFE REUSE / SPDX conventions (`REUSE.toml`). This structure keeps contracts, wire schemas, and portable bus drivers frictionless to adopt (`Apache-2.0`), while ensuring that improvements to the core DSP engine (`MPL-2.0`) and FPGA gateware / hardware schematics (`CERN-OHL-W-2.0`) remain open-source.

---

## 1. Subsystem License Matrix

| Subsystem / Path | SPDX Identifier | Canonical Text Reference | Practical Effect |
| :--- | :---: | :--- | :--- |
| **`crates/sdr-dsp/`** (Core DSP Kernel) | `MPL-2.0` | `https://www.mozilla.org/en-US/MPL/2.0/` | File-level weak copyleft: modifications to existing `.rs` files must be shared under `MPL-2.0`, while larger projects can link and combine them cleanly. |
| **`targets/*`** (ESP32-P4 ESP-IDF, Linux SBC, STM32, Host Sim) | `MPL-2.0` | `https://www.mozilla.org/en-US/MPL/2.0/` | Platform integration code and DMA/RTOS adapters remain open under `MPL-2.0`. |
| **`sim/*`** (Cocotb, SymbiYosys Formal, `>128-bit` Oracles) | `MPL-2.0` | `https://www.mozilla.org/en-US/MPL/2.0/` | Verification harnesses and golden models remain open under `MPL-2.0`. |
| **`rtl/**`** (SystemVerilog Core, Bridges & Board Targets) | `CERN-OHL-W-2.0` | `https://cern-ohl.web.cern.ch/` | Weakly reciprocal open hardware/HDL license: modified RTL sources must be published under `CERN-OHL-W-2.0`, while permitting integration into broader commercial boards or SoCs. |
| **`hardware/**`** (Schematics, BOM, RF Bench Logs) | `CERN-OHL-W-2.0` | `https://cern-ohl.web.cern.ch/` | Derived PCB/AFE designs must release modified design sources under `CERN-OHL-W-2.0`. |
| **`spec/**`** (SystemRDL 2.0, AXI4-S, VITA-49, Frontend Profiles) | `Apache-2.0` | `https://www.apache.org/licenses/LICENSE-2.0` (`LICENSE-APACHE`) | Permissive boundary contracts with explicit patent grant (Section 3) and trademark protection (Section 6). |
| **`crates/sdr-core/`** (Vocabulary, Newtypes, Port Traits, Wire Codecs) | `Apache-2.0` | `https://www.apache.org/licenses/LICENSE-2.0` (`LICENSE-APACHE`) | Any contributor or vendor can implement `RfFrontend`, `DdcEngine`, or `SignalStage` without copyleft friction. |
| **`crates/driver-*` & `crates/frontend-*`** (Portable `embedded-hal` Drivers) | `Apache-2.0` | `https://www.apache.org/licenses/LICENSE-2.0` (`LICENSE-APACHE`) | Generic hardware drivers (`driver-tuner-fi12xx`, `driver-fpga-ddc`, `frontend-direct-hf`, `frontend-r820t`, `frontend-zero-if-iq`) remain permissively reusable across the Rust embedded ecosystem. |
| **`docs/**` & Top-Level Governance (`README.md`, `LEGAL.md`, `CONTRIBUTING.md`)** | `Apache-2.0` | `https://www.apache.org/licenses/LICENSE-2.0` (`LICENSE-APACHE`) | Documentation and governance policies are permissively licensed with attribution and trademark protection. |

---

## 2. SPDX File Header Convention

Every new source file committed to OpenStrata MUST carry an explicit SPDX header on line 1 (or immediately below the shebang):

* **Rust (`crates/sdr-dsp/`, `targets/`, `sim/`):** `// SPDX-License-Identifier: MPL-2.0`
* **Rust (`crates/sdr-core/`, `crates/driver-*/`, `crates/frontend-*/`):** `// SPDX-License-Identifier: Apache-2.0`
* **SystemVerilog (`rtl/**`):** `// SPDX-License-Identifier: CERN-OHL-W-2.0`
* **SystemRDL (`spec/*.rdl`):** `// SPDX-License-Identifier: Apache-2.0`
* **Python (`sim/**`):** `# SPDX-License-Identifier: MPL-2.0`

---

## 3. Dependency & Inbound Contribution Rules

1. **Cargo Dependencies:** All third-party crates pulled into `crates/*` or `targets/*` must have SPDX expressions compatible with `MPL-2.0` and `Apache-2.0` (e.g., `MIT`, `Apache-2.0`, `MIT OR Apache-2.0`, `BSD-2-Clause`, `BSD-3-Clause`, `ISC`, `Zlib`, `MPL-2.0`). Strong-copyleft (`GPL`/`AGPL`) dependencies are prohibited in library crates.
2. **Inbound Contributions:** By submitting a pull request to OpenStrata, contributors license their changes under the SPDX license designated for the modified path in `REUSE.toml` and this policy.
