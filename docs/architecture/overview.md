# OpenStrata Architecture Overview

> **Status:** `[WIP, Work In Progress]` — Architectural Specification (Pre-Implementation)

## 1. System Mission and Topological Partitioning

OpenStrata implements a modular, multi-target **superheterodyne hybrid Software-Defined Radio (SDR)** spanning analog RF front-ends, multi-vendor FPGA digital down-converters (DDC), and heterogeneous software DSP hosts (MCUs, Linux SBCs, and host simulators).

```text
[Antenna]
   │
   ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ RF Analog Front-End (AFE) — Variant Axis V1                             │
│  Reference: Salvaged FI12xx Can Tuner (48–860 MHz, I2C 4-byte PLL)      │
│  + Manual/DAC RF AGC + EPCOS M1967D SAW (41.25–45.75 MHz IF)            │
│  + Post-SAW Buffer/LNA (~15–20 dB)                                      │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │ Bandlimited Analog IF (~41.25–45.75 MHz)
                                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ Digitizer & Clocking Domain — Variant Axis V2                           │
│  Reference: 12-bit High-BW ADC (AD9226) + Dedicated Low-Jitter XO       │
│  (e.g., 36 MHz or 40 MHz) feeding ADC CLK and FPGA CLK in parallel      │
│  Bandpass Undersampling: 3rd Nyquist Zone -> First Nyquist Image        │
└───────────────────────────────┬─────────────────────────────────────────┘
                                │ Parallel CMOS Data + Sample Clock
                                ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ FPGA Gateware (Vendor-Neutral Core + Thin Target Shell) — Axis V3       │
│  Primary Target: Muse Lab iCESugar-Pro v1.3 + Dock (LFE5U-25F-6BG256C)  │
│                                                                         │
│  [ADC Capture] -> [AXI4-S] -> [NCO/CORDIC Mixer (32-bit FTW)]           │
│                            -> [Hogenauer CIC Decimator (exact W_cic)]   │
│                            -> [Inverse-Sinc Compensation FIR]           │
│                            -> [Cummings Gray Async FIFO (CDC)]          │
│                            -> [IQ Stream Framer (SPI / PARLIO / I2S)]   │
│  Control Plane: [SPI/AXIL Bridge] <-> [PeakRDL SystemRDL 2.0 CSRs]      │
└───────────────┬─────────────────────────────────────┬───────────────────┘
                │ Control Bus (SPI/I2C)               │ I/Q Stream (DMA)
                ▼                                     ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ Host / MCU / SBC Software Stack (5-Layer Ports & Adapters) — Axis V4    │
│  Primary MCU: ESP32-P4 Rev 1.3 (ESP-IDF, CONFIG_ESP32P4_SELECTS_REV_    │
│               LESS_V3=y) | Portable: STM32, Orange Pi RV2/6, RK3588     │
│                                                                         │
│  Core 1 / RT Thread (no_alloc, lock-free):                              │
│    DMA RX -> SPSC BipBuffer (bbq2) -> VSB SAW Equalizer FIR             │
│    -> Swappable SignalStage (WFM / NFM / AM / SSB / Raw IQ)             │
│    -> Decimated Audio / PSD FFT Waterfall                               │
│  Core 0 / Network Plane:                                                │
│    VITA-49.2 UDP I/Q Stream + Postcard Control + WebSDR / Audio-over-IP │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 2. Five-Layer Software Architecture (Ports & Adapters)

Following Cockburn (2005), Parnas (1972), and Ousterhout (2018), all software dependencies point **strictly inward**. Inner layers never import OS, SDK, or target-silicon crates.

| Layer | Crate / Directory | `no_std` / Safety Contract | Responsibility | Forbidden Dependencies |
| :---: | :--- | :--- | :--- | :--- |
| **0** | `crates/sdr-core` (vocabulary & wire) | `#![no_std]`, `#![forbid(unsafe_code)]` | Validated physical newtypes (`Hz`, `SampleRateHz`, `GainDb`), `#[non_exhaustive]` errors (`core::error::Error`), VITA-49.2 framing, Postcard control schema | Any HAL, OS, `std`, allocator |
| **1** | `crates/sdr-core` (ports) | `#![no_std]`, `#![forbid(unsafe_code)]` | Minimal versioned capability traits: `RfFrontend`, `DdcEngine`, `IqStreamSource`, `ControlBus`, `SignalStage` | Any concrete driver or SDK |
| **2** | `crates/sdr-dsp` | `#![no_std]`, `#![forbid(unsafe_code)]`, `no_alloc` | Deterministic DSP blocks: VSB SAW equalizer, channel FIR/IIR, WFM/NFM/AM/SSB demodulators, Costas/PLL carrier sync, windowing & FFT waterfall | Any HAL, I/O, mutexes, `esp-idf-*`, `libc` |
| **3** | `crates/driver-tuner-fi12xx`, `crates/driver-fpga-ddc` | `#![no_std]`, `#![forbid(unsafe_code)]` | Portable chip/gateware drivers written strictly against `embedded-hal` 1.0 (`I2c`, `SpiDevice`, `Pwm`) and SystemRDL-derived CSR maps | `esp-idf-hal`, `embassy-stm32`, `linux-embedded-hal` |
| **4** | `targets/*` (`esp32p4-idf`, `linux-sbc`, `stm32-embassy`, `host-sim`) | Isolated `unsafe` strictly inside DMA/MMIO adapters | Board init, SDK glue (`esp-idf-svc`/`esp-idf-hal`), DMA buffer placement & cache coherency, RTOS/Linux thread scheduling, networking | Must not duplicate Layer 2 DSP or Layer 3 driver logic |

---

## 3. Modular Algorithm Swapping (`SignalStage` Pattern)

To make demodulators, equalizers, and channel filters effortless to replace without runtime heap allocation:

1. **Uniform `SignalStage<In, Out>` Contract:** Every DSP stage implements explicit `reconfigure(&mut self, cfg) -> Result<(), Error>`, `process_block(&mut self, input: &[In], output: &mut [Out]) -> Result<usize, Error>`, and `reset(&mut self)` methods.
2. **MCU Static Dispatch (`enum DemodChain`):** On ESP32-P4 and STM32, algorithms are composed inside a static `enum` with pre-allocated state structs. Switching from `Wfm` to `Nfm`, `AmEnvelope`, `SsbWeaver`, or `RawIqPassthrough` requires zero heap allocation and executes deterministically via `reset()` + `reconfigure()`.
3. **Linux SBC Flowgraph Bridge (FutureSDR):** On Orange Pi RV2 / Orange Pi 6 Plus / Rockchip RK3588, a thin generic wrapper adapts any `SignalStage` into a `FutureSDR` async `Block` (Volz, Koch & Bloessl, 2023), enabling multi-core scheduling and heterogeneous acceleration without rewriting Layer 2 math.
4. **Reuse of Existing Safe DSP Primitives:** Layer 2 is explicitly structured to consume permissive, allocation-free Rust DSP building blocks where compatible (`rtcore-dsp`, `rtwin`, `TimeLessFFT` / `rtfft-rs`, `rtconv-simd`), gated by strict `Apache-2.0`/`MIT`/`MPL-2.0` license compliance.

---

## 4. Real-Time Execution, DMA & Cache-Coherency Model

Across ESP32-P4 (RISC-V with L1/L2 cache + GDMA), STM32H7 (Cortex-M7 with write-back D-Cache), and Linux SBCs (ARM64/RISC-V):

* **Zero-Allocation Real-Time Path:** The DMA ISR and DSP processing thread/task perform zero `malloc`/`free`, zero blocking mutex locks, and zero blocking network syscalls.
* **Lock-Free SPSC Transport:** DMA ingress communicates with the DSP worker via a single-producer/single-consumer BipBuffer (`bbq2` in `no_std`, `rtrb` on Linux) providing contiguous DMA slices with explicit `Acquire`/`Release` atomic ordering (`volatile` is never used as a synchronization primitive).
* **Explicit Cache Coherency:** Non-coherent DMA buffers are aligned and padded to full cache-line boundaries (**64 bytes** on RISC-V/ESP32-P4/ARM64; **32 bytes** on Cortex-M7) to prevent false sharing, or placed in non-cacheable TCM/MPU regions. RX DMA follows **pre-DMA invalidate + post-DMA invalidate + hardware barrier (`fence`/`DSB`)**; TX DMA follows **clean + barrier** prior to transfer launch.
* **Dual-Core Partitioning (ESP32-P4 Rev 1.3 / FreeRTOS):**
  * **Core 1 (High-Priority RT Task):** DMA IQ consumer, VSB equalization, active `SignalStage` demodulation, and decimated audio/spectrum production.
  * **Core 0 (Control & Network Plane):** ESP-IDF Ethernet PoE / Wi-Fi 6 stack, VITA-49.2 UDP streamer, Postcard control server, I2C tuner tuning, and AGC updates.

---

## 5. Multi-Vendor FPGA Gateware Architecture (Hybrid SystemVerilog + Amaranth)

1. **Vendor-Neutral Core (`rtl/core/`, `ADR-0007`):** Combines **Amaranth HDL (Python, `amaranth.lib.wiring`)** for math-driven parameterized DSP datapaths (`ddc_nco_cordic` $\to$ `ddc_cic_decimator` $\to$ `ddc_fir_comp`, plus optional Farrow/IFIR/FRM/QR-RLS blocks consuming pre-quantized `Q_{m.n}` manifests from `sim/oracles/`) with hand-authored **SystemVerilog (IEEE 1800-2017 subset)** for `cdc_gray_async_fifo.sv`, `iq_stream_framer.sv`, `ddc_core_top.sv`, and SVA formal boundaries. All stages communicate exclusively via **AXI4-Stream** (`tdata`, `tvalid`, `tready`, `tlast`). Zero vendor primitives allowed in `rtl/core/`.
2. **Authoritative CSR Map (`spec/ddc_csr.rdl`):** Register addresses, bitfields, reset values, and access policies are authored once in SystemRDL 2.0 and generated for both FPGA (`PeakRDL-regblock`) and Rust (`driver-fpga-ddc`).
3. **Thin Target Shells (`rtl/targets/<board>/`):** Pure SystemVerilog wrappers isolating board clock generation (PLL/oscillator pass-through), reset synchronizers (async-assert / sync-deassert per clock domain), I/O buffers, explicit DSP/BRAM primitive wrappers when required, and timing/pin constraints (`.lpf`, `.cst`/`.sdc`, `.xdc`, `.qsf`).
4. **Build & Verification Orchestration:** Amaranth emits direct Yosys RTLIL (OSS CAD Suite) and clean Verilog managed via **FuseSoC + Edalize**, so the same core simulates under Amaranth's Python simulator and `Verilator`/`Cocotb`, proves properties under `SymbiYosys`, and synthesizes across `Yosys/nextpnr-ecp5`, `openXC7/nextpnr-xilinx`, `Yosys/nextpnr-himbaechel`, Gowin EDA, Vivado, and Quartus.
