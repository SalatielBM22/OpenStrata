# Contracts and Interface Design Specification

> **Status:** `[WIP, Work In Progress]` — Contract-First Boundary Registry

OpenStrata applies **Contract-First Engineering** and disciplined **API Design** (Hyrum's Law, the One-Version Rule, Parse-Don't-Validate, and consistent error semantics) to every cross-module and cross-language boundary.

---

## 1. Authoritative Boundary Artifacts

Every boundary has **exactly one** machine-checkable source of truth. Duplicate handwritten definitions across docs, RTL, Amaranth generators, and Rust are prohibited.

| Boundary | Provider | Consumer(s) | Authoritative Artifact | Generation / Verification Mechanism |
| :--- | :--- | :--- | :--- | :--- |
| **B1 — FPGA Control & Status Registers (CSR)** | FPGA Gateware (`rtl/core/`, `rtl/bridges/`) | `crates/driver-fpga-ddc` (Rust `no_std`) | `spec/ddc_csr.rdl` (Accellera **SystemRDL 2.0**) | `PeakRDL-regblock` $\to$ SystemVerilog CSR block (`hwif_in`/`hwif_out`); PeakRDL exporter $\to$ Rust register definitions + Cocotb register test |
| **B2 — Intra-FPGA DSP Datapath** | Each `rtl/core/` DSP stage (Amaranth or SystemVerilog) | Downstream `rtl/core/` stage | **ARM AMBA AXI4-Stream** (`IHI 0051B`) profile in `spec/axi4s-profile.md` | `amaranth.lib.wiring` signature checks + Verilator `--lint-only -Wall` + SVA handshake assertions (`tvalid` stability until `tready`) |
| **B3 — Physical Bus Abstraction** | Platform HALs (`esp-idf-hal`, `embassy-stm32`, `linux-embedded-hal`, `embedded-hal-mock`) | Layer 3 front-end & DDC drivers (`crates/driver-*`, `crates/frontend-*`) | **`embedded-hal` 1.0** (`I2c`, `SpiDevice`, `Pwm`) | Rust type-checker + `embedded-hal-mock` contract test suite on host |
| **B4 — Host DSP Stage Interface** | DSP algorithms (`crates/sdr-dsp`) | `targets/*` (`esp32p4-idf`, `linux-sbc`, `host-sim`) | `crates/sdr-core` port traits (`SignalStage`, `RfFrontend`, `DdcEngine`, `IqStreamSource`) | Host unit tests + `>128-bit` oracle tests + SemVer checks |
| **B5 — I/Q Network Stream** | Host network plane (`targets/*`) | Desktop/WebSDR/CLI clients | **ANSI/VITA 49.2-2017** profile (`spec/vita49-profile.md`, crate `vita49`) | Wire round-trip & malformed-packet boundary tests |
| **B6 — Control & Telemetry RPC** | Host control plane | Web UI / CLI / Automation | `spec/control-schema.md` (**Postcard** versioned schema) | Deterministic serialization vectors + backward-compatibility tests |
| **B7 — RF Front-End Profile & Calibration** | Front-end driver / profile (`spec/profiles/`) | `HybridTuningPlanner` (`sdr-core`) & `PassbandEqualizer` (`sdr-dsp`) | `spec/frontend-profile-schema.md` (`FrontendCapabilities` + `PassbandCalibration`) | Boundary validation + multi-receiver `HybridTuningPlanner` property tests (`ADR-0006`) |
| **B8 — Pre-Quantized DSP Coefficient & VLSI Schedule Manifest** | `sim/oracles/` (`Python/mpmath` & `Julia/BigFloat` `>128-bit`) | `rtl/core/` Amaranth DSP generators (`ADR-0007`) & `sim/cocotb/` `0 LSB` scoreboards | `spec/dsp-coeff-manifest.schema.json` (**JSON Schema 2020-12**, shared with `TesseraSyn`) | Fail-loud consumer audit: dual SHA-256 (`payloadSha256`, `tapsBinarySha256`), exact $Q_{m.n}$ bounds, recalculated $L_1$-norm bit-growth, Parhi folding ($D_F \ge 0$) / C-slowing checks, and zero implicit re-quantization |

---

## 2. Core Interface Design Rules

### 2.1 Hyrum's Law & Information Hiding
* Treat every observable behavior (register reset state, sample packing endianness, error variant, frame ordering, backpressure semantics) as a public commitment.
* Never leak internal hardware storage details (raw I2C tuner divider bits, raw FPGA fixed-point shift offsets, or ESP-IDF C `esp_err_t` integers) across public crate boundaries. Map them at the adapter boundary into canonical domain types.

### 2.2 One-Version Rule & Additive Evolution
* Evolve contracts additively: add optional fields, new enum variants (on `#[non_exhaustive]` enums), or new CSR register offsets while preserving existing field types and semantics.
* Never silently repurpose an existing register bitfield or wire field. Any breaking change requires incrementing the contract major version (`CAPABILITY_VERSION` CSR register and control protocol major version).

### 2.3 Parse, Don't Validate (Boundary-Only Validation)
* **Validate strictly at edges:**
  * User/network control requests (`Hz`, `SampleRateHz`, `DecimationRatio`, `GainDb`).
  * Untrusted external hardware reads (I2C PLL status byte, FPGA CSR `MAGIC`/`VERSION` registers, VITA-49 packet headers).
  * Pre-quantized DSP coefficient manifests (`spec/dsp-coeff-manifest.schema.json`) before Amaranth elaborates RTL.
* **Trust validated newtypes internally:** Once constructed as `FrequencyHz`, `ValidDecimationRatio`, or `ValidatedFtw`, inner DSP kernels (`sdr-dsp`) operate without redundant runtime checks.

### 2.4 Consistent Error Semantics (`no_std`)
* Every fallible public API returns `core::result::Result<T, OpenStrataError>` (or subsystem-specific `#[non_exhaustive]` error enum implementing `core::error::Error`, stable in `no_std` since Rust 1.81).
* Distinguish unambiguously between:
  * **Invalid input / out-of-range configuration** (caller bug, non-retryable without changing input),
  * **Transient bus / stream overrun / underflow** (retryable or recoverable via resync),
  * **Hardware / contract mismatch** (wrong FPGA `MAGIC`/CSR version, PLL unlock timeout, silicon fault).
* Panicking convenience helpers (if ever added outside core) route through a single `#[cold] #[inline(never)]` stub; Layer 0–3 library paths never panic on caller or hardware error.

### 2.5 Idempotency & Reconfiguration Semantics
* Control-plane mutations (`SetCenterFrequency`, `SetAgcGain`, `SelectDemodulator`, `SetDecimation`) are modeled as **idempotent desired-state commands** carrying a monotonic `command_seq` / idempotency key where transport retries can occur (UDP/HTTP).
* Applying the same `(command_seq, payload_hash)` twice returns the acknowledged state without resetting DSP filter memory unnecessarily; reusing a `command_seq` with a different payload fails loudly with `Error::IdempotencyConflict`.
* Every hardware reconfiguration exposes three explicit states: `Applied`, `Rejected`, or `Unknown` (timeout/bus fault requiring explicit CSR readback reconciliation).

---

## 3. Initial Conceptual CSR Map (Contract Preview for `spec/ddc_csr.rdl`)

*Planned logical register blocks (exact offsets to be frozen in `spec/ddc_csr.rdl` prior to RTL/driver coding):*

| Register | Access | Width | Semantic Contract |
| :--- | :---: | :---: | :--- |
| `MAGIC_ID` | RO | 32-bit | Constant ASCII `0x4F53_5452` (`"OSTR"`) for hardware discovery |
| `CONTRACT_VER` | RO | 32-bit | `[31:16]` Major, `[15:8]` Minor, `[7:0]` Patch — checked at driver probe |
| `CAPABILITIES` | RO | 32-bit | Bitmask: CORDIC width, max CIC stages/ratio, FIR comp present, dual-ADC I/Q support |
| `CTRL` | RW | 32-bit | Soft reset, DDC enable, ingress mode (`0` = Real IF/RF, `1` = Complex Zero-IF I/Q), spectral inversion flag, test-pattern enable |
| `STATUS` | RO / W1C | 32-bit | ADC clip sticky flag (W1C), Gray FIFO overflow/underflow sticky flags (W1C), PLL/clock lock |
| `NCO_FTW` | RW | 32-bit | 32-bit Frequency Tuning Word: $\text{FTW} = \text{round}(2^{32} \cdot f_{\text{nco}} / f_s)$ |
| `CIC_DECIM` | RW | 32-bit | Runtime decimation ratio $R \in [R_{\min}, R_{\max}]$ + output shift compensation |
| `FRAME_LEN` | RW | 32-bit | Number of complex I/Q pairs per AXI4-S `tlast` burst / DMA block |

---

## 4. Mandatory 7-Step Contract Change Protocol

Never modify RTL or Rust implementation first and back-fill the contract afterward:

1. **Propose** the consumer need and assess backward-compatibility impact (SemVer / CSR version).
2. **Edit** the canonical artifact under `spec/` or `crates/sdr-core`.
3. **Review** the contract diff across both provider (RTL / oracle / driver) and consumer (DSP / Amaranth / host / client) views.
4. **Regenerate** derived RTL CSR blocks (`PeakRDL`), Amaranth-emitted datapaths, and Rust types using pinned, offline, least-privilege generators.
5. **Update** provider and consumer implementations against the regenerated contract.
6. **Verify** both sides against the *same* contract artifact (Amaranth/Verilator/Cocotb + Rust mock & round-trip tests).
7. **Merge** only when generated diffs are audited and all contract tests pass.
