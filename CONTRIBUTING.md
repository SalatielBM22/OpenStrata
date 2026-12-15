# Contributing & Engineering Governance

OpenStrata follows strict systems, RTL, DSP, and contract-first engineering standards so that multi-vendor FPGA gateware and heterogeneous Rust firmware remain maintainable over years of hardware evolution.

## 1. Mandatory Pre-Implementation Gates

No pull request adding RTL, Amaranth generators, DSP kernels, drivers, or platform adapters may be merged without documenting gate compliance in its PR description:

```text
G1: PASS | G2: PASS | G3: PASS | G4: PASS | G5: PASS
```

* **G1 — Research, Specification & Reuse:** Ground every algorithm, protocol, and primitive in primary literature or official vendor documentation. Reuse permissively or `MPL-2.0`-compatibly licensed primitives before writing custom infrastructure, respecting crate boundary licenses (`Apache-2.0` crates must only depend on permissive crates).
* **G2 — Architecture, Hybrid Gateware & File-Size Budget:** Respect the 5-layer dependency direction (inner layers never depend on outer adapters) and the hybrid gateware split (`ADR-0007`: Amaranth `amaranth.lib.wiring` generators consuming `spec/dsp-coeff-manifest.schema.json` in `rtl/core/`; pure IEEE 1800 SystemVerilog for silicon shells, CDC/RDC, CSR bridges, and SVA). Target **150–400 LOC** per authored source file; trigger a mandatory split review above **600–800 LOC** (excluding generated register maps or lookup tables). Zero orphan files (`utils.rs`, `misc.sv`) at root `src/`.
* **G3 — Contract-First & Ubiquitous Vocabulary:** Never change a register map, coefficient manifest schema, wire schema, or public trait in code first. Update the authoritative artifact under `spec/` or `crates/sdr-core/` first, review the diff, regenerate derived code, and verify both consumer and provider against the same contract.
* **G4 — Hardware, CDC/RDC & Coherency Hygiene:** Separate hardware-independent state from bus/MMIO access. Document cache-line alignment (32 B / 64 B), memory ordering (`Acquire`/`Release`), CDC synchronizers / Gray async FIFOs, reset sequencing, and STA constraints. Never guess pinouts; cite the exact schematic or vendor CSV.
* **G5 — Verification, Sanitizers, Packing & Bit-Exact Oracles:**
  * **Rust Core/Drivers:** `cargo test`, `cargo clippy -- -D warnings`, ASan/UBSan on host FFI, `cargo +nightly miri test` on any `unsafe` adapter, and BMOA (`<B, M, O>`) numerical attribution separate from Fisher-Yates A/A benchmarks.
  * **RTL & Amaranth:** Fail-loud `spec/dsp-coeff-manifest.schema.json` SHA-256/$L_1$/Parhi verification, `verilator --lint-only -Wall`, Amaranth/Cocotb bit-exact `0 LSB` scoreboard against `>128-bit` quantized-input oracles, post-synthesis DSP/BRAM packing audits (`targetResourceBudgets`), and SymbiYosys formal checks for CDC FIFOs and FSMs.

## 2. Stratified Licensing Discipline (See `LICENSING.md`)

Every new file MUST include a valid `SPDX-License-Identifier` matching `REUSE.toml`:
* **`MPL-2.0`** for `crates/sdr-dsp/`, `targets/`, `sim/cocotb/`, and `sim/oracles/`.
* **`CERN-OHL-W-2.0`** for `hardware/`, `rtl/`, and `sim/formal/`.
* **`Apache-2.0`** for `spec/`, `crates/sdr-core/`, `crates/driver-*`, `crates/frontend-*`, and `docs/`.

Copyleft-only (`GPL`/`AGPL`) source code must never be copied into OpenStrata crates or RTL modules, and any PR proposing RF transmission (TX), jamming, spoofing, or decryption will be closed immediately per `LEGAL.md`.
