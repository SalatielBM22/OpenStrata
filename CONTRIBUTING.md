# Contributing & Engineering Governance

OpenStrata follows strict systems, RTL, DSP, and contract-first engineering standards so that multi-vendor FPGA gateware and heterogeneous Rust firmware remain maintainable over years of hardware evolution.

## 1. Mandatory Pre-Implementation Gates

No pull request adding RTL, DSP kernels, drivers, or platform adapters may be merged without documenting gate compliance in its PR description:

* **G1 — Research, Specification & Reuse:** Ground every algorithm, protocol, and primitive in primary literature or official vendor documentation. Reuse permissively licensed (`Apache-2.0`, `MIT`, `BSD`, `MPL-2.0`) primitives before writing custom infrastructure.
* **G2 — Architecture & File-Size Budget:** Respect the 5-layer dependency direction (inner layers never depend on outer adapters). Target **150–400 LOC** per source file; trigger a mandatory split review above **600–800 LOC** (excluding generated register maps or lookup tables). Zero orphan files (`utils.rs`, `misc.sv`) at root `src/`.
* **G3 — Contract-First & Ubiquitous Vocabulary:** Never change a register map, wire schema, or public trait in code first. Update the authoritative artifact under `spec/` or `crates/sdr-core/` first, review the diff, regenerate derived code, and verify both consumer and provider against the same contract.
* **G4 — Hardware, CDC/RDC & Coherency Hygiene:** Separate hardware-independent state from bus/MMIO access. Document cache-line alignment (32 B / 64 B), memory ordering (`Acquire`/`Release`), CDC synchronizers / Gray async FIFOs, reset sequencing, and STA constraints. Never guess pinouts; cite the exact schematic or vendor CSV.
* **G5 — Verification, Sanitizers & Bit-Exact Oracles:**
  * **Rust Core/Drivers:** `cargo test`, `cargo clippy -- -D warnings`, ASan/UBSan on host FFI, and `cargo +nightly miri test` on any `unsafe` adapter.
  * **RTL:** `verilator --lint-only -Wall`, Cocotb bit-exact `0 LSB` scoreboard against `>128-bit` quantized-input oracles, and SymbiYosys formal checks for CDC FIFOs and FSMs.

## 2. Stratified Licensing Discipline (`LICENSING.md` / `REUSE.toml`)

All contributions must follow OpenStrata's stratified SPDX license assignment:
* **Core DSP, Targets & Simulation (`crates/sdr-dsp/`, `targets/`, `sim/`):** `MPL-2.0`.
* **FPGA RTL & Hardware Schematics (`rtl/`, `hardware/`):** `CERN-OHL-W-2.0`.
* **Contracts, Core Vocabulary/Ports, Generic Drivers & Docs (`spec/`, `crates/sdr-core/`, `crates/driver-*`, `crates/frontend-*`, `docs/`):** `Apache-2.0`.

Strong-copyleft (`GPL`/`AGPL`) source code must never be copied into OpenStrata crates or RTL modules, and any PR proposing RF transmission (TX), jamming, spoofing, or decryption will be closed immediately per `LEGAL.md`.
