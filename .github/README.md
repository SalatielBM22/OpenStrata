# `.github/` — Planned Continuous Integration Verification Gates `[WIP]`

When implementation begins, automated GitHub Actions workflows will enforce:
1. **`rust-host-ci.yml`:** `cargo fmt --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace`, `cargo +nightly miri test` (unsafe adapters), and file-size budget / orphan-file lints.
2. **`rtl-sim-formal-ci.yml`:** `verilator --lint-only -Wall`, `PeakRDL` contract drift check (`spec/ddc_csr.rdl` vs. generated artifacts), `Cocotb` `0 LSB` oracle scoreboards, `SymbiYosys` formal CDC/AXI4-S checks, and open-source synthesis smoke test (`Yosys` + `nextpnr-ecp5` for `iCESugar-Pro v1.3`).
3. **`esp32p4-idf-build.yml`:** Dedicated ESP-IDF build check validating `riscv32imafc-esp-espidf` with `CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y`.
