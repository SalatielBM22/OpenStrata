# OpenStrata — System Architecture Specification

> **Status:** `[WIP, Work In Progress]` — Architectural Blueprint (Pre-Implementation)
> **Design Philosophy:** *Information Hiding* (Parnas, 1972), *Deep Modules* (Ousterhout, 2018), *Ports & Adapters / Write Core Once, Adapt Everywhere* (Cockburn, 2005), *Ubiquitous Language* (Evans, 2003), and *Contract-First* boundaries.

---

## 1. Architectural Objectives

OpenStrata separates **electromagnetic signal physics**, **digital hardware front-end processing**, **portable real-time DSP**, and **platform-specific I/O/OS plumbing** into strictly stratified layers (*strata*).

The system must satisfy four non-negotiable engineering goals:

1. **Zero MCU / OS Lock-In:** Support **ESP32-P4 Silicon Rev 1.3** (which requires **ESP-IDF** because bare-metal `esp-hal` dropped pre-v3.0 silicon) without allowing ESP-IDF types, FreeRTOS primitives, or Espressif C FFI symbols to leak into drivers or DSP algorithms. The exact same drivers and DSP crates must compile unchanged on **STM32** (Embassy/RTIC), **Linux SBCs** (Orange Pi RV2, Orange Pi 6 Plus / CIX Sky1, Rockchip RK3588), and **Host/CI**.
2. **Zero FPGA Vendor Lock-In:** Deliver the initial hardware DDC on the **Muse Lab iCESugar-Pro v1.3 + Dock (`Lattice LFE5U-25F-6BG256C`)** while maintaining 100% vendor-neutral RTL in `rtl/core/`, portable across **Gowin (`GW5A-25`)**, **AMD/Xilinx (7-Series/Zynq)**, and **Intel/Altera (Cyclone)**.
3. **Swappable Algorithms at Compile-Time and Runtime:** Any demodulator, channel equalizer, window function, or resampler must be replaceable behind a small, orthogonal trait (`SignalStage<In, Out>`) or `AXI4-Stream` RTL port without touching bus drivers or transport code.
4. **Scientific & Metrological Verifiability:** Every fixed-point FPGA block and `no_std` Rust DSP block must be testable bit-for-bit on host machines against higher-precision oracles (`f64` and `>128-bit` `BigFloat`/`mpmath`) before touching physical RF hardware.

---

## 2. Five-Layer Software Stratification (Ports & Adapters)

```text
Direction of Dependencies: ALWAYS INWARD (Layer 4 -> 3 -> 2 -> 1 -> 0)

Layer 4: targets/*            (Platform Adapters: ESP-IDF, Linux SBC, STM32, Host)
           │  implements platform bus/DMA/network/threading
           ▼
Layer 3: crates/driver-*      (Hardware Drivers: embedded-hal 1.0, no_std)
           │  implements Layer 1 ports (RfFrontend, DdcEngine)
           ▼
Layer 2: crates/sdr-dsp       (Composable DSP Kernel: no_std, #![forbid(unsafe_code)])
           │  implements SignalStage<In, Out> over Layer 0 vocabulary
           ▼
Layer 1: crates/sdr-core      (Ports/Traits: RfFrontend, DdcEngine, IqStreamSource)
           │
           ▼
Layer 0: crates/sdr-core      (Canonical Vocabulary, Newtypes, Errors, Wire Codecs)
```

### Layer Responsibilities & Anti-Bloat Rules

| Layer | Directory | Allowed Dependencies | Forbidden Dependencies |
| :--- | :--- | :--- | :--- |
| **Layer 0 & 1** | `crates/sdr-core` | `core`, `postcard` (optional), `vita49` (no_std subset or wire parser) | `std` (default), `esp-idf-*`, `libc`, `embedded-hal` vendor HALs |
| **Layer 2** | `crates/sdr-dsp` | `sdr-core`, `rtcore-dsp`, `rtwin`, `TimeLessFFT`/`rtfft-rs`, `rtconv-simd` | `std`, `alloc` in hot path, `unsafe`, OS/HAL crates |
| **Layer 3** | `crates/driver-*` | `sdr-core`, `embedded-hal` 1.0, `embedded-hal-async`, `device-driver` | `esp-idf-*`, `stm32*`, `linux-embedded-hal`, OS threads |
| **Layer 4** | `targets/*` | Layer 0–3 + target SDK (`esp-idf-hal`/`svc`, `linux-embedded-hal`, `embassy-stm32`, `futuresdr`) | Duplicating DSP math or PLL bit-packing logic |

**File-Size & Cohesion Budget:**
- Target **150–400 LOC** per source file (single design secret per module).
- **Mandatory Split Review** at **600–800 LOC** (excluding generated LUTs or PeakRDL register definitions).
- Zero catch-all files (`utils.rs`, `helpers.sv`, `misc.h`).

---

## 3. RF / IF Frequency Plan & Bandpass Sampling Architecture

### 3.1 Analog Signal Chain (Reclaimed Superheterodyne Can Tuner)

```text
RF Input (48–860 MHz)
  │
  ▼
[Can Tuner RF LNA + Mixer + Local Oscillator (I2C 4-byte PLL)]
  │  External Manual/DAC RF AGC (1–4 V control loop; never left floating)
  ▼
[IF SAW Filter: EPCOS M1967D — Standard M/N TV Passband: ~41.25–45.75 MHz]
  │  Note: ~15–20 dB insertion loss + Nyquist VSB slope across passband
  ▼
[Post-SAW Differential/Single-Ended IF Buffer (+15 to +20 dB, 50 Ω output)]
  │  Coaxial Tap (RG316/RG174) before TDA9800T input
  ▼
[Bandpass-Sampling ADC: Analog Devices AD9226 (12-bit, up to 65 MSPS, 750 MHz FPBW)]
  │  Clocked by DEDICATED low-jitter crystal oscillator (NOT FPGA internal PLL!)
  ▼
[FPGA DDC Front-End]
```

### 3.2 Bandpass Sampling (Sub-Nyquist) Geometry

Using Vaughan, Scott & White (1991) bandpass sampling theory:
- Desired IF passband: $f_L = 41.25\text{ MHz}$, $f_H = 45.75\text{ MHz}$, bandwidth $B \approx 4.5\text{ MHz}$ (full channel nominal $6\text{ MHz}$).
- Nominal ADC sampling clock: **$f_{s,\text{adc}} = 36.000\text{ MHz}$** (crystal oscillator).
- Nyquist zones at $f_{s,\text{adc}} = 36\text{ MHz}$:
  - Zone 1: $0 \to 18\text{ MHz}$
  - Zone 2: $18 \to 36\text{ MHz}$ (spectrally inverted)
  - **Zone 3: $36 \to 54\text{ MHz}$ (non-inverted!)**
- Because $36\text{ MHz} < f_L = 41.25\text{ MHz} < f_H = 45.75\text{ MHz} < 54\text{ MHz}$, the entire SAW passband lies strictly inside the **3rd Nyquist Zone** with generous guard margins ($5.25\text{ MHz}$ below, $8.25\text{ MHz}$ above):
  $$f_{\text{alias}} = f_{\text{IF}} - f_{s,\text{adc}} \in [5.25\text{ MHz},\; 9.75\text{ MHz}]$$
- **No spectral inversion** occurs (odd Nyquist zone), and alias-band guard margins relax analog anti-aliasing requirements beyond what the `EPCOS M1967D` already provides.
- **Alternative clock variant:** $f_{s,\text{adc}} = 40.000\text{ MHz}$ places Zone 3 at $40 \to 60\text{ MHz}$, mapping $41.25\text{–}45.75\text{ MHz} \to 1.25\text{–}5.75\text{ MHz}$ (lower guard band $1.25\text{ MHz}$ — tighter SAW skirt requirement, hence `36 MHz` is the primary nominal design point).

---

## 4. Multi-FPGA Digital Down-Converter (DDC) Architecture

### 4.1 Internal Datapath (100% Vendor-Neutral `rtl/core/`)

All DSP processing blocks in `rtl/core/` communicate exclusively via **AXI4-Stream** (`tdata`, `tvalid`, `tready`, `tlast`) and expose configuration/telemetry via a **PeakRDL-generated CSR block** from `spec/ddc_csr.rdl`.

```text
adc_clk domain (36 MHz, dedicated XO)                         host_bus_clk domain
┌───────────────────────────────────────────────────────────┐ ┌────────────────────┐
│ [ADC Capture Reg]                                         │ │                    │
│        │ 12-bit signed (Q1.11)                            │ │                    │
│        ▼                                                  │ │                    │
│ [32-bit NCO / Pipelined CORDIC Mixer] (sub-0.01 Hz step)  │ │                    │
│        │ Complex I/Q (16-bit)                             │ │                    │
│        ▼                                                  │ │                    │
│ [Hogenauer CIC Decimator (N=4, M=1, R=16..1024)]          │ │                    │
│   Exact internal width W_cic = W_in + ceil(N*log2(R*M))   │ │                    │
│   Zero internal saturation (modulo wrap exactness)        │ │                    │
│        │ Convergent Round-Half-to-Even + Sym. Saturation  │ │                    │
│        ▼                                                  │ │                    │
│ [Symmetry-Folded Inverse-Sinc Compensation FIR]           │ │                    │
│   Compensates CIC sinc^N passband droop                   │ │                    │
│        │ AXI4-Stream I/Q (Q1.15, 16-bit I + 16-bit Q)     │ │                    │
│        ▼                                                  │ │                    │
│ [Cummings Gray-Code Asynchronous CDC FIFO] ===============┼>│ [IQ Stream Framer] │
└───────────────────────────────────────────────────────────┘ │  (SPI / I2S /      │
                                                              │   PARLIO / AXI)    │
┌───────────────────────────────────────────────────────────┐ └────────────────────┘
│ [Control Bridge: spi_to_csr / axil_to_csr] <==============┼─ Host Control Bus
│        │ APB3 / AXI4-Lite                                 │
│        ▼                                                  │
│ [PeakRDL-regblock CSR] --(2-FF / MCP sync)--> adc_clk     │
└───────────────────────────────────────────────────────────┘
```

### 4.2 Coarse + Fine Dual-Loop Tuning

The analog can tuner PLL only steps in coarse increments ($50\text{ kHz}$ or $62.5\text{ kHz}$). OpenStrata achieves sub-Hertz tuning resolution via a coordinated two-stage tuning equation in `sdr-core`:

$$f_{\text{tuned}} = f_{\text{LO,coarse}}(N_{\text{PLL}}) - f_{\text{IF,center}} + f_{\text{NCO,fine}}(\Delta\phi)$$

With a 32-bit NCO phase accumulator at $f_{s,\text{adc}} = 36\text{ MHz}$:
$$\Delta f_{\text{NCO}} = \frac{36 \times 10^6}{2^{32}} \approx 0.00838\text{ Hz}$$

---

## 5. Multi-Platform Compute & Real-Time Execution Topology

### 5.1 ESP32-P4 (Silicon Rev 1.3 via ESP-IDF) — Initial MCU Target

- **Isolation Boundary:** `targets/esp32p4-idf/` has its own `Cargo.toml` (excluded from the default host workspace) and pins `CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y` in `sdkconfig.defaults`.
- **Dual-Core Partitioning (FreeRTOS AMP-style pinning):**
  - **Core 1 (Hard Real-Time DSP Task, highest priority, zero heap alloc, zero mutex):** Consumes I/Q DMA blocks (`PARLIO RX`, `I2S`, or `SPI` GDMA) via a lock-free SPSC BipBuffer (`bbq2` / `bbqueue`), runs `sdr-dsp` (VSB equalizer FIR, channel filter, demodulator, FFT), and pushes audio/spectrum frames to Core 0.
  - **Core 0 (Control & Network Plane):** Runs I2C tuner PLL/AGC control, FPGA CSR SPI transactions, Ethernet PoE / Wi-Fi 6 stack (`esp-idf-svc`), VITA-49.2 UDP streamer, and Postcard control server.
- **DMA Cache Coherency:** All GDMA buffers are aligned and padded to **64-byte cache-line boundaries** and synchronized via `esp_cache_msync()` (`ESP_CACHE_MSYNC_FLAG_DIR_M2C` for RX invalidation, `ESP_CACHE_MSYNC_FLAG_DIR_C2M` for TX write-back) or allocated in non-cacheable internal DMA SRAM.

### 5.2 Linux SBC Target (Orange Pi RV2, Orange Pi 6 Plus CIX, Rockchip RK3588)

- Uses `linux-embedded-hal` (`i2cdev`, `spidev`, `gpiod`) to drive the exact same `driver-tuner-fi12xx` and `driver-fpga-ddc` crates.
- High-rate I/Q ingestion via `spidev`, Linux **IIO**, **UIO/DMA-BUF**, or UDP **VITA-49.2** from the ESP32-P4/FPGA bridge.
- Wraps Layer 2 `SignalStage` blocks into **FutureSDR** asynchronous blocks for heterogeneous multi-core scheduling (`SCHED_FIFO` RT threads).

### 5.3 Bare-Metal STM32 Target (H7 / G4 / U5)

- Uses `embassy-stm32` (or `stm32h7xx-hal`) with MPU non-cacheable DMA regions (32-byte cache-line alignment on Cortex-M7) and dedicated high-priority interrupt executor (or RTIC SRP priority ceiling) for DSP, strictly separated from cooperative async networking/USB tasks.

---

## 6. Swappable Algorithm Model (`SignalStage`)

Instead of hard-wired demodulator loops, Layer 2 (`crates/sdr-dsp`) composes stateful, zero-allocation stages:
1. **Static Dispatch on MCUs:** A compile-time `enum DemodPipeline` selects active chains (`Wfm`, `Nfm`, `AmEnvelope`, `SsbWeaver`, `RawIq`) with zero dynamic allocation and zero vtable overhead in hot loops.
2. **Dynamic Flowgraph on Linux SBCs / Host:** A thin adapter wraps any `SignalStage` into a `FutureSDR` block.
3. **Ecosystem Reuse:** Reuses verified `no_std`, `#![forbid(unsafe_code)]` DSP primitives (`rtcore-dsp` for `Q1.15`/`Q1.31`/`Double64`/dither, `rtwin` for spectral windows, `TimeLessFFT`/`rtfft-rs` for waterfall FFTs, and `rtconv-simd` for VSB/channel FIR equalization).
