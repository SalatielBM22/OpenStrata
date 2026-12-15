# `spec/` — Single Source of Truth Boundary Contracts `[WIP]`

* **License:** `Apache-2.0` (`SPDX-License-Identifier: Apache-2.0`; see `LICENSING.md` / `REUSE.toml`).

All machine-checkable boundary artifacts live exclusively in this directory. Never duplicate register maps, quantized coefficient tables, or wire schemas manually across RTL, Amaranth generators, and Rust.

## Authoritative Artifacts
* [`dsp-coeff-manifest.schema.json`](dsp-coeff-manifest.schema.json) — JSON Schema (2020-12) contract for pre-quantized `Q_{m.n}` DSP coefficient & VLSI schedule manifests exported by `sim/oracles/` (Python `mpmath` / Julia `BigFloat`) and consumed verbatim by Amaranth DSP generators in `rtl/core/` (enforcing exact $L_1$-norm accumulator bounds, Parhi folding $D_F \ge 0$ / C-slowing proofs, nominal gain, and dual SHA-256 integrity per `ADR-0007`; shared with `TesseraSyn`).
* [`frontend-profile-schema.md`](frontend-profile-schema.md) — Declarative RF front-end capability and passband-calibration profile contract (`Boundary B7`, `ADR-0006`).

## Planned Authoritative Artifacts
* `ddc_csr.rdl` — Accellera **SystemRDL 2.0** register map for the FPGA DDC (compiled via `PeakRDL-regblock` to SystemVerilog and exported to `crates/driver-fpga-ddc`).
* `axi4s-profile.md` — Intra-FPGA AMBA AXI4-Stream (`IHI 0051B`) width, `tuser` metadata, and `tlast` frame-boundary specification.
* `vita49-profile.md` — ANSI/VITA 49.2-2017 stream ID, context packet fields, and `Q1.15` payload packing profile.
* `control-schema.md` — Versioned `no_std` Postcard control/telemetry command schema and idempotency contract.
