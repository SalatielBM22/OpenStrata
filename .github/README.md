# `.github/` — Planned Continuous Integration Verification Gates `[WIP]`

* **License:** `Apache-2.0` (`REUSE.toml`).

When implementation begins, automated GitHub Actions workflows will enforce OpenStrata's five engineering gates and stratified licensing policy (`LICENSING.md` / `REUSE.toml`):

1. **`reuse-and-contracts-ci.yml`:** `reuse lint` (verifying `Apache-2.0`, `MPL-2.0`, and `CERN-OHL-W-2.0` headers plus zero `Apache-2.0 -> MPL-2.0` reverse dependencies), JSON Schema validation on `spec/dsp-coeff-manifest.schema.json`, `PeakRDL` contract drift check on `spec/ddc_csr.rdl`, and file-size/layering lints (150–400 LOC target; blocking >600–800 LOC authored files; zero vendor primitives in `rtl/core/`).
2. **`rust-host-ci.yml`:** MSRV check (**Rust 1.93**) + stable toolchain (`cargo fmt --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace`), `cargo +nightly miri test` (audited Layer 4 `unsafe` adapters), and `>128-bit` oracle / BMOA regression suites.
3. **`rtl-amaranth-formal-ci.yml`:** Deterministic Amaranth manifest SHA-256/Parhi audit & Verilog/RTLIL regeneration check (`ADR-0007`), `verilator --lint-only -Wall`, `0 LSB` Amaranth/Cocotb oracle scoreboards, `SymbiYosys` formal CDC/AXI4-S proofs, post-synthesis DSP/BRAM packing audit (`targetResourceBudgets`), and open-source synthesis smoke test (`Yosys` + `nextpnr-ecp5` for `iCESugar-Pro v1.3` and `openXC7` for `Colorlight i9+ XC7A50T`).
4. **`esp32p4-idf-build.yml`:** Dedicated ESP-IDF build check validating `riscv32imafc-esp-espidf` with `CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y` (`ADR-0002`).
