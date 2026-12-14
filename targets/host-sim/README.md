# Verification Target — Host Simulator & Bench Runner `[WIP]`

* Runs Layers 0–3 on x86-64 / ARM64 hosts using `embedded-hal-mock`, recorded `.cf32`/`.cs16`/VITA-49 captures, or direct pipes from the `Verilator`/`Cocotb` FPGA DDC simulation.
* Enables full ASan/UBSan, `cargo +nightly miri test` (on any adapter `unsafe`), and `>128-bit` oracle regression checks in milliseconds on CI.
