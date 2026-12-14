# Ubiquitous Language Glossary

> **Status:** `[WIP, Work In Progress]` — Canonical Vocabulary (Evans, 2003)

All layers of OpenStrata — documentation, SystemRDL registers, SystemVerilog ports, Rust traits, error enums, and telemetry schemas — MUST use these exact terms, suffixes, and units. Synonym drift (e.g., mixing `freq`, `frequency`, `fc_mhz`, and `hz` for the same concept) is prohibited.

---

## 1. Domain Nouns & Physical Units

| Canonical Term | Suffix / Type | Unit / Domain | Definition |
| :--- | :--- | :--- | :--- |
| **RF Center Frequency** | `rf_center_hz` / `FrequencyHz(u64)` | Hz | Desired carrier frequency at the antenna input (e.g., `100_100_000 Hz`). |
| **Local Oscillator Frequency** | `lo_hz` / `FrequencyHz(u64)` | Hz | Tuner synthesizer frequency ($f_{\text{LO}} = f_{\text{RF}} + f_{\text{IF}}$ for high-side injection). |
| **Intermediate Frequency (IF)** | `if_center_hz` / `FrequencyHz(u64)` | Hz | Center of the analog SAW filter passband (reference `M1967D`: ~43.5 MHz nominal, 41.25–45.75 MHz band). |
| **ADC Sample Rate** | `adc_sample_rate_hz` / `SampleRateHz(u32)` | S/s (Hz) | Physical conversion rate of the digitizer (e.g., `36_000_000` or `40_000_000` S/s). |
| **Baseband Sample Rate** | `baseband_rate_hz` / `SampleRateHz(u32)` | S/s (Hz) | Complex I/Q rate exiting the FPGA DDC (`adc_sample_rate_hz / total_decimation`). |
| **Nyquist Zone** | `nyquist_zone` (`u8`, $\ge 1$) | Dimensionless | $k = \lfloor 2 f_{\text{IF}} / f_s \rfloor + 1$; even $k$ implies spectral inversion (`is_spectrum_inverted = true`). |
| **Frequency Tuning Word** | `nco_ftw` (`u32`) | Phase step / $2^{32}$ | 32-bit unsigned phase increment per ADC sample in the FPGA NCO. |
| **Decimation Ratio** | `decimation_ratio` (`u16`) | Factor $R$ | Integer downsampling factor of a CIC or FIR stage. |
| **RF AGC Control** | `agc_level_mv` / `GainDb` | mV or dB | Front-end automatic/manual gain control bias applied to the tuner LNA. |
| **I/Q Sample Pair** | `IqSample<T>` (`i`, `q`) | Signed scalar | Complex baseband envelope $z[n] = I[n] + j Q[n]$; `Q1.15` (`i16`) on wire, `f32` or `Q1.31` in host DSP. |
| **Amplitude / Power Scale** | `dBFS` / `dBm` / `dBc` | Decibels | Full-scale digital reference (`dBFS`, AES17-2020), absolute RF power (`dBm` into 50 Ω), carrier-relative (`dBc`). |
| **Latency / Timing** | `*_ns` / `*_cycles` | ns / clock cycles | Explicit nanoseconds or hardware clock ticks — never ambiguous bare integers. |
| **Memory & Alignment** | `*_bytes` / `*_samples` | Bytes / samples | Buffer sizes, DMA transfer lengths, and cache-line alignments. |

---

## 2. Fixed-Point Representation Notation ($Q_{m.n}$)

* Signed two's-complement format **`Q(m).(n)`** has 1 sign bit, $m-1$ integer magnitude bits (or 0 when $m=1$), and $n$ fractional bits; total width $W = m + n$.
* Examples used in OpenStrata:
  * **`Q1.11`** (12-bit signed): ADC sample normalized to $[-1, 1 - 2^{-11}]$.
  * **`Q1.15`** (16-bit signed, `i16`): Complex I/Q stream exiting FPGA DDC (`iq_stream_framer`).
  * **`Q1.31`** (32-bit signed, `i32`): High-dynamic-range fixed-point host DSP path (`rtcore-dsp`).

---

## 3. Naming Conventions Across Languages

* **Rust (`crates/*`, `targets/*`):** Follow *Rust API Guidelines* (`C-NAMING`): `as_` (cheap borrow), `to_` (converting/costly), `into_` (consuming), `try_` (fallible), `is_`/`has_` (boolean predicates). Avoid redundant module prefixes (`tuner::Config`, not `tuner::TunerConfig`).
* **SystemVerilog (`rtl/*`):** Lowercase `snake_case`; explicit directional suffixes on ports (`_i` input, `_o` output, `_io` inout), active-low reset suffix `_ni` (`rst_ni`), AXI4-Stream prefixes `s_axis_*` (slave/sink) and `m_axis_*` (master/source).
* **SystemRDL (`spec/ddc_csr.rdl`):** `UPPER_SNAKE_CASE` for register and bitfield identifiers (`NCO_FTW`, `STATUS.FIFO_OVF`).
* **Errors:** Single consistent `#[non_exhaustive]` error taxonomy implementing `core::error::Error` (`InvalidParameter`, `BusFault`, `ContractMismatch`, `Overrun`, `Underflow`, `LockTimeout`, `IdempotencyConflict`).
