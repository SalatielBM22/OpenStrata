# `sim/` — Simulation, Formal Verification & `>128-Bit` Oracles `[WIP]`

* **License:** `MPL-2.0` (`LICENSING.md` / `REUSE.toml`).

Enforces Gate G5 (bit-exact `0 LSB` RTL verification, SVA formal proofs, and `>128-bit` quantized-input metrology).

* **`sim/cocotb/`** — Verilator + Cocotb async scoreboards driving stimulus across all `rtl/core/` AXI4-Stream blocks and checking `0 LSB` parity against bit-exact fixed-point reference models.
* **`sim/formal/`** — SymbiYosys (`.sby`) BMC and k-induction proofs for `cdc_gray_async_fifo.sv` (never overflow/underflow, pointer monotonicity, Gray single-bit transitions) and AXI4-Stream protocol compliance.
* **`sim/oracles/`** — `>128-bit` quantized-input oracles (`Python/mpmath` with `mp.dps >= 50` and/or `Julia BigFloat` $\ge$ 256-bit), CIC inverse-sinc & VSB SAW FIR coefficient generators, and BMOA (`<B, M, O>`) audit scripts.
