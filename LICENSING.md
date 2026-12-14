# OpenStrata Stratified Licensing Policy (`LICENSING.md`)

OpenStrata uses a **stratified open-source and open-hardware licensing model** tailored to each architectural boundary. This ensures that core DSP algorithms, FPGA gateware, and physical hardware schematics remain reciprocally open, while contracts, wire schemas, and portable `embedded-hal` drivers remain permissively reusable across the broader embedded ecosystem.

---

## 1. License Allocation by Layer and Directory

| License (SPDX Identifier) | Scope / Directories | Engineering Rationale | Canonical Text URL |
| :--- | :--- | :--- | :--- |
| **`MPL-2.0`** *(Primary Software & DSP License)* | `crates/sdr-dsp/`, `targets/` (`esp32p4-idf`, `linux-sbc`, `stm32-embassy`, `host-sim`), `sim/cocotb/`, `sim/oracles/` | File-level weak copyleft: any modifications to OpenStrata's DSP kernels, adapters, or verification oracles must be shared under `MPL-2.0`, while remaining compatible with `Apache-2.0` and `GPL-3.0` Larger Works. | `https://www.mozilla.org/en-US/MPL/2.0/` |
| **`CERN-OHL-W-2.0`** *(Primary Hardware & Gateware License)* | `hardware/` (schematics, KiCad PCB, BOM), `rtl/` (`rtl/core/`, `rtl/bridges/`, `rtl/targets/*`, `.core` manifests), `sim/formal/` | CERN Open Hardware Licence v2 (Weakly Reciprocal): purpose-built for physical electronics and HDL/RTL; requires sharing modifications to covered hardware/gateware files while permitting integration alongside permissive components. | `https://cern-ohl.web.cern.ch/` |
| **`Apache-2.0`** *(Contracts, Generic Crates & Docs)* | `spec/` (SystemRDL 2.0, wire schemas, frontend profiles), `crates/sdr-core/`, `crates/driver-*`, `crates/frontend-*`, `docs/` | Permissive with explicit patent grant/retaliation, `NOTICE` attribution retention, and trademark protection; allows third parties to build compatible drivers and front-end profiles without friction. | `https://www.apache.org/licenses/LICENSE-2.0` |

---

## 2. SPDX File Header Convention

Every source file (`*.rs`, `*.sv`, `*.rdl`, `*.py`, `*.jl`, `*.toml`) committed to OpenStrata MUST carry an explicit SPDX license header matching its directory tier:

* **Layer 2 DSP & Layer 4 Adapters (`MPL-2.0`):**
  `// SPDX-License-Identifier: MPL-2.0`
* **RTL Gateware & Hardware Artifacts (`CERN-OHL-W-2.0`):**
  `// SPDX-License-Identifier: CERN-OHL-W-2.0`
* **Contracts, Core Vocabulary, Generic Drivers & Docs (`Apache-2.0`):**
  `// SPDX-License-Identifier: Apache-2.0`

---

## 3. Compatibility & Dependency Hygiene

* **Inward Dependency Flow:** `MPL-2.0` (`crates/sdr-dsp`, `targets/*`) and `CERN-OHL-W-2.0` (`rtl/*`) depend cleanly on `Apache-2.0` contracts and types (`crates/sdr-core`, `spec/*`). Conversely, `Apache-2.0` crates (`sdr-core`, `driver-*`, `frontend-*`) MUST NOT import `MPL-2.0` crates so their permissive licensing stays unencumbered.
* **Third-Party Dependencies:** All external Cargo crates and RTL dependencies must be compatible with `MPL-2.0` and `Apache-2.0` (such as `MIT`, `Apache-2.0`, `BSD-2-Clause`, `BSD-3-Clause`, `ISC`, or `MPL-2.0`). Strong-copyleft (`GPL`/`AGPL`) code must never be copied into OpenStrata.
