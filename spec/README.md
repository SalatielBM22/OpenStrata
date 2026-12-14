# `spec/` — Single Source of Truth Boundary Contracts `[WIP]`

All machine-checkable boundary artifacts live exclusively in this directory. Never duplicate register maps or wire schemas manually across RTL and Rust.

## Planned Authoritative Artifacts
* `ddc_csr.rdl` — Accellera **SystemRDL 2.0** register map for the FPGA DDC (compiled via `PeakRDL-regblock` to SystemVerilog and exported to `crates/driver-fpga-ddc`).
* `axi4s-profile.md` — Intra-FPGA AMBA AXI4-Stream (`IHI 0051B`) width, `tuser` metadata, and `tlast` frame-boundary specification.
* `vita49-profile.md` — ANSI/VITA 49.2-2017 stream ID, context packet fields, and `Q1.15` payload packing profile.
* `control-schema.md` — Versioned `no_std` Postcard control/telemetry command schema and idempotency contract.
