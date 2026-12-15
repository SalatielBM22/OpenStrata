# `rtl/core/` — Vendor-Neutral AXI4-Stream DDC Core `[WIP]`

Zero vendor primitives (`EHXPLLL`, `rPLL`, `MULT18X18`, `DSP48E1`, `MMCME2_ADV`, `RAMB36E1`, `ALTPLL`) permitted here. Every block must pass `verilator --lint-only -Wall`, post-synthesis DSP/BRAM packing audits, SVA formal checks (on CDC/control boundaries), and `0 LSB` Python/Cocotb verification against `>128-bit` oracles (`ADR-0007`).

## Planned Core Modules (150–400 LOC Target Each)
* **Amaranth Parameterized DSP Datapaths (`amaranth.lib.wiring`, consuming pre-quantized `sim/oracles/` manifests):**
  * `ddc_nco_cordic` — 32-bit phase accumulator + pipelined circular CORDIC quadrature mixer (with $1/K_n$ pre-scaling, Meher et al. 2009).
  * `ddc_cic_decimator` — Exact-width Hogenauer CIC decimator ($W_{\text{cic}} = W_{\text{in}} + \lceil N\log_2(RM)\rceil$, runtime-programmable $R$, modulo wrap-around confined strictly inside integrators/combs).
  * `ddc_fir_comp` — Symmetry-folded / registered-MAC inverse-sinc compensation FIR (plus optional Vaidyanathan–Nguyen Half-Band cascade) with $L_1$-norm accumulator sizing, convergent round-half-to-even, and symmetric saturation.
* **Hand-Authored SystemVerilog Core Boundaries (`IEEE 1800-2017`):**
  * `cdc_gray_async_fifo.sv` — Cummings SNUG 2002 Gray-code asynchronous FIFO bridging `adc_clk` $\leftrightarrow$ `host_bus_clk` (formally verified via SVA/SymbiYosys).
  * `iq_stream_framer.sv` — AXI4-Stream `Q1.15` I/Q packetizer feeding SPI / I2S / PARLIO / Gigabit UDP VITA-49 bridges with sticky overflow detection.
  * `ddc_core_top.sv` — Purely structural composition wiring Amaranth-emitted AXI4-Stream DSP stages, CDC FIFOs, and the `PeakRDL`-generated CSR block (`hwif_in`/`hwif_out`).

## Planned High-Capacity Optional AXI4-Stream Accelerators (Amaranth Generators; Target: `XC7A50T` 120 `DSP48E1`)
* `ddc_farrow_asrc` — Even-$N$ Modified / Transposed Farrow fractional-delay resampler with symmetric pre-adders.
* `ddc_ifir_frm_channelizer` — Sharp IFIR / FRM / Hao et al. (2023) cascaded complementary multi-channel extractor or Iterated FFA parallel FIR.
* `ddc_qrrls_notch` — Givens-rotation CORDIC QR-RLS narrowband RFI canceller.
