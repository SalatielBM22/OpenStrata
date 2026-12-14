# OpenStrata — Ubiquitous Language & API Design Glossary

> **Status:** `[WIP, Work In Progress]` — Canonical Terminology (Evans, 2003; Rust API Guidelines; King, 2019)

Every module across RTL (`rtl/`), Register Specifications (`spec/`), Rust crates (`crates/`), Platform Targets (`targets/`), and Documentation (`docs/`) MUST use the exact nouns, physical units, numeric formats, and naming rules defined below.

---

## 1. Domain Glossary

| Canonical Term | Definition | Forbidden Synonyms / Drift |
| :--- | :--- | :--- |
| **RF Frequency (`rf_freq_hz`)** | Carrier frequency at the antenna input of the tuner ($48\text{–}860\text{ MHz}$). | `tune_f`, `chan_freq`, `f_in` |
| **IF Frequency (`if_freq_hz`)** | Intermediate Frequency centered in the SAW filter passband ($\approx 43.5\text{ MHz}$ center; $41.25\text{–}45.75\text{ MHz}$ span). | `base_if`, `saw_freq` |
| **Sample Rate (`sample_rate_hz`)** | Sampling frequency at a specific stage (`adc_sample_rate_hz`, `iq_sample_rate_hz`, `audio_sample_rate_hz`). | `fs`, `rate`, `baud` |
| **NCO Offset (`nco_offset_hz`)** | Signed frequency shift applied by the digital NCO/CORDIC mixer inside the FPGA. | `lo_fine`, `shift_val` |
| **Decimation Ratio (`decimation_ratio`)** | Integer sample-rate reduction factor $R$ applied by CIC or FIR stages. | `decim`, `div`, `down_k` |
| **RF AGC Control (`rf_agc_mv`)** | Analog gain-control voltage applied to the tuner LNA AGC input (millivolts). | `gain_raw`, `agc_dac` |
| **I/Q Sample (`IqSample<T>`)** | Complex baseband pair `(i: T, q: T)` representing in-phase and quadrature components. | `ComplexPair`, `RawSample` |
| **DDC (`DdcEngine`)** | Digital Down-Converter (NCO + CIC + Compensation FIR + CDC FIFO) residing on FPGA. | `fpga_dsp`, `downconv` |
| **Signal Stage (`SignalStage<In, Out>`)** | Pure, stateful, zero-allocation DSP processing unit in `crates/sdr-dsp`. | `FilterNode`, `DspStep` |
| **CSR (`ddc_csr`)** | Control & Status Registers defined authoritatively in `spec/ddc_csr.rdl` (SystemRDL 2.0). | `regs`, `cfg_map` |
| **Stream Frame (`IqFrame`)** | Contiguous block of `IqSample`s plus monotonic sequence number, sample rate, center frequency, and overflow flags. | `PacketBuf`, `Chunk` |

---

## 2. Explicit Physical Units & Suffix Rules

Never pass bare integers or floats without unit suffixes in variable names, CSR fields, or serialization schemas:

| Physical Quantity | Canonical Suffix | Rust Newtype / Representation |
| :--- | :--- | :--- |
| Frequency | `_hz` | `FrequencyHz(u64)` / `OffsetHz(i64)` |
| Time / Latency | `_ns`, `_us`, `_ms` | `DurationNs(u64)` |
| Voltage | `_mv` | `Millivolts(u16)` |
| Gain / Power / Attenuation | `_db`, `_dbfs`, `_dbm`, `_cdB` | `Decibels(f32)` or `Centibels(i16)` |
| Memory / Alignment | `_bytes`, `_words` | `usize` |
| Fixed-Point Format | `q1_11`, `q1_15`, `q1_31` | Explicit width + sign in type & RTL signal name |

---

## 3. API & Interface Naming Conventions

### 3.1 Rust API Guidelines (`crates/*`)
- **Conversions:** `as_` (cheap borrowed view), `to_` (value/costly conversion), `into_` (consuming conversion), `try_` (fallible operation returning `Result`).
- **Predicates:** `is_`, `has_`, `can_` (return `bool`).
- **No Redundant Prefixes:** Inside `mod tuner`, name types `Config` and `Error`, NOT `TunerConfig` / `TunerError`.
- **Error Discipline:**
  - Single consistent strategy across all crates: `Result<T, Error>` where `Error: core::error::Error + Debug + Display`.
  - Every public error enum is `#[non_exhaustive]`.
  - Never mix `Option`, sentinel values (`-1`), and panics for recoverable failures.
  - Any convenience unwrap/expect wrapper (if ever provided outside core) routes through a `#[cold] #[inline(never)]` helper.
- **Type-Tagged Opaque Handles:** Hardware/plan-specific buffers (e.g., DMA descriptors, FFT plans) carry type-level or metadata compatibility tags so mismatched buffers fail explicitly at compile time or boundary validation.
- **Boundary Validation Only:** Validate external inputs (CLI, UDP/Postcard frames, raw CSR reads, I2C status bytes) once at system edges; internal `sdr-dsp` loops trust validated types.

### 3.2 SystemVerilog RTL Naming (`rtl/*`)
- **Clocks & Resets:** `clk_<domain>` (e.g., `clk_adc`, `clk_bus`), active-low synchronous reset `rst_n_<domain>`.
- **AXI4-Stream Ports:** `<prefix>_tdata`, `<prefix>_tvalid`, `<prefix>_tready`, `<prefix>_tlast`.
- **CDC Crossings:** Prefix signals crossing clock domains explicitly with `cdc_<src>_to_<dst>_*` so automated lint/review catches any unsynchronized crossing immediately.
- **Sequential vs. Combinational Signals:** `_q` / `_d` (or `_reg` / `_next`) consistently within a module.

### 3.3 Evolution, SemVer & Hyrum's Law
- **Additive Evolution:** Prefer adding optional fields/variants/CSRs over mutating or repurposing existing ones.
- **One-Version Rule:** Do not ship parallel incompatible versions of `sdr-core` traits simultaneously; evolve cleanly via SemVer and documented deprecation windows.
- **Idempotency on Control Commands:** Control-plane tuning commands (`SetRfFrequency`, `SetNcoOffset`, `SetDecimation`) are strictly **idempotent** by design — repeating the same command converges the hardware to the same deterministic state without side-effect duplication.
