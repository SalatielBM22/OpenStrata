# `crates/` — Portable `no_std` Rust Workspace (Layers 0–3) `[WIP]`

All crates under `crates/` MUST enforce `#![no_std]` and `#![forbid(unsafe_code)]`, compile and pass unit/property tests on any host machine without embedded SDKs, and carry zero dependencies on `esp-idf-*`, `embassy-*`, `stm32*`, or `libc`.

| Crate | Layer | SPDX License | Responsibility |
| :--- | :---: | :---: | :--- |
| [`sdr-core/`](sdr-core/README.md) | 0 + 1 | `Apache-2.0` | Ubiquitous vocabulary, validated physical newtypes, `#[non_exhaustive]` errors, receiver-agnostic `RfFrontend` + `FrontendCapabilities` + `HybridTuningPlanner`, `DdcEngine`, `IqStreamSource`, `SignalStage`, VITA-49.2 & Postcard contracts |
| [`sdr-dsp/`](sdr-dsp/README.md) | 2 | `MPL-2.0` | Allocation-free `SignalStage` kernels: generic `PassbandEqualizer`, `IqImbalanceDcCorrector`, channel FIR/IIR, Farrow ASRC, WFM/NFM/AM/SSB demodulators, QR-RLS, SR-KF/SR-UKF, SWT/SST, MMSE-LSA |
| [`driver-tuner-fi12xx/`](driver-tuner-fi12xx/README.md) | 3 | `Apache-2.0` | Optional Layer 3 driver #1 (Low-BOM Reference): `embedded-hal` 1.0 I2C 4-byte PLL + RF AGC bias driver |
| [`frontend-direct-hf/`](frontend-direct-hf/README.md) | 3 | `Apache-2.0` | Optional Layer 3 driver #2: Zero-tuner Direct HF Sampling (0–30 MHz) `RfFrontend` adapter |
| [`frontend-r820t/`](frontend-r820t/README.md) | 3 | `Apache-2.0` | Optional Layer 3 driver #3: `embedded-hal` 1.0 Low-IF integrated RFIC (`R820T2`/`R860`) template |
| [`frontend-zero-if-iq/`](frontend-zero-if-iq/README.md) | 3 | `Apache-2.0` | Optional Layer 3 driver #4: Direct-conversion Zero-IF quadrature (`I/Q`) front-end template |
| [`driver-fpga-ddc/`](driver-fpga-ddc/README.md) | 3 | `Apache-2.0` | Portable `embedded-hal` 1.0 CSR driver derived from `spec/ddc_csr.rdl` (NCO FTW, CIC decimation, real/I-Q ingress mode, overflow/clip status) |
