# `rtl/core/` — Vendor-Neutral AXI4-Stream DDC Core `[WIP]`

Zero vendor primitives (`EHXPLLL`, `rPLL`, `MULT18X18`, `DSP48E1`, `ALTPLL`) permitted here. Every block must pass `verilator --lint-only -Wall`, SVA formal checks, and `0 LSB` Cocotb verification against `>128-bit` oracles.

## Planned Modules (150–400 LOC Target Each)
* `ddc_nco_cordic.sv` — 32-bit phase accumulator + pipelined circular CORDIC quadrature mixer (with $1/K_n$ pre-scaling, Meher et al. 2009).
* `ddc_cic_decimator.sv` — Exact-width Hogenauer CIC decimator ($W_{\text{cic}} = W_{\text{in}} + \lceil N\log_2(RM)\rceil$, runtime-programmable $R$, modulo wrap-around confined strictly inside integrators/combs).
* `ddc_fir_comp.sv` — Symmetry-folded / registered-MAC inverse-sinc compensation FIR with convergent round-half-to-even and symmetric saturation.
* `cdc_gray_async_fifo.sv` — Cummings SNUG 2002 Gray-code asynchronous FIFO bridging `adc_clk` $\leftrightarrow$ `host_bus_clk`.
* `iq_stream_framer.sv` — AXI4-Stream `Q1.15` I/Q packetizer feeding SPI / I2S / PARLIO host links with sticky overflow detection.
* `ddc_core_top.sv` — Purely structural composition wiring AXI4-Stream stages and the `PeakRDL`-generated CSR block.
