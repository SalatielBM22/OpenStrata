# `crates/` — Portable `no_std` Rust Workspace (Layers 0–3) `[WIP]`

All crates under `crates/` MUST enforce `#![no_std]` and `#![forbid(unsafe_code)]`, compile and pass unit/property tests on any host machine without embedded SDKs, and carry zero dependencies on `esp-idf-*`, `embassy-*`, `stm32*`, or `libc`.

| Crate | Layer | Responsibility |
| :--- | :---: | :--- |
| [`sdr-core/`](sdr-core/README.md) | 0 + 1 | Ubiquitous vocabulary, validated physical newtypes, `#[non_exhaustive]` errors, port traits, VITA-49.2 & Postcard wire contracts |
| [`sdr-dsp/`](sdr-dsp/README.md) | 2 | Allocation-free `SignalStage` kernels: VSB SAW equalizer, channel FIR/IIR, WFM/NFM/AM/SSB demodulators, Costas/PLL sync, waterfall FFT |
| [`driver-tuner-fi12xx/`](driver-tuner-fi12xx/README.md) | 3 | Portable `embedded-hal` 1.0 driver for FI12xx-class 4-byte I2C TV PLL tuners + RF AGC bias control |
| [`driver-fpga-ddc/`](driver-fpga-ddc/README.md) | 3 | Portable `embedded-hal` 1.0 CSR driver derived from `spec/ddc_csr.rdl` (NCO FTW, CIC decimation, overflow/clip status) |
