# `spec/frontend-profile-schema.md` — Declarative RF Front-End Profile Contract `[WIP]`

> **Boundary ID:** `B7` (see `docs/architecture/contracts-and-interfaces.md` and `ADR-0006`)

To ensure OpenStrata never hardcodes a single receiver board, every RF front-end hardware configuration is described by a declarative **Front-End Profile** consumed by `HybridTuningPlanner` (`crates/sdr-core`) and `PassbandEqualizer` (`crates/sdr-dsp`).

---

## 1. Profile Fields (Authoritative Schema)

| Field | Type / Unit | Description |
| :--- | :--- | :--- |
| `profile_id` | String (`snake_case`) | Unique identifier (e.g., `"direct_hf_0_30mhz"`, `"fi12xx_m1967d_salvaged"`, `"r820t2_low_if"`, `"tayloe_zero_if_iq"`). |
| `rf_min_hz` / `rf_max_hz` | `u64` (`Hz`) | Validated tuneable RF range (`0` to `30_000_000` for HF direct sampling; `48_000_000` to `860_000_000` for FI12xx). |
| `pll_step_hz` | `u32` (`Hz`) | Hardware synthesizer step (`0` if no LO; `50_000` or `62_500` for 4-byte TV PLLs; `1` for fractional-N RFICs). |
| `if_architecture` | Tagged Enum | One of: `DirectRf`, `SuperhetRealIf { if_center_hz, usable_bw_hz, high_side_lo }`, `LowIf { if_center_hz, usable_bw_hz }`, `ZeroIfQuadrature { usable_bw_hz }`. |
| `gain_topology` | Tagged Enum | `Fixed`, `ContinuousAgcBias { min_mv, max_mv }`, or `DiscreteStages { stages: [...] }`. |
| `passband_eq_taps` | `Option<&[f32]>` | Optional linear/minimum-phase equalizer FIR taps compensating analog filter tilt (e.g., VSB SAW slope) or `None` for flat front-ends. |
| `iq_calibration` | `Option<IqCalParams>` | Optional gain/phase imbalance and DC-offset priors for `ZeroIfQuadrature` front-ends. |

---

## 2. Planned Reference Profiles (`spec/profiles/`)

1. **`direct_hf_0_30mhz.toml`** — Passive anti-aliasing LPF + direct ADC sampling (`DirectRf`, `pll_step_hz = 0`, flat passband, zero tuner driver required).
2. **`fi12xx_m1967d_salvaged.toml`** — Low-BOM salvaged TV can tuner (`SuperhetRealIf`, `if_center_hz = 43_500_000`, `usable_bw_hz = 4_000_000`, `pll_step_hz = 62_500`, `high_side_lo = true`, `ContinuousAgcBias`, pre-synthesized VSB SAW equalization taps).
3. **`r820t2_low_if.toml`** — Integrated Low-IF tuner (`LowIf`, `if_center_hz = 3_570_000`, `usable_bw_hz = 2_400_000`, fine fractional-N step, multi-stage LNA/Mixer/VGA gain).
4. **`zero_if_quadrature.toml`** — Direct-conversion I/Q receiver (`ZeroIfQuadrature`, dual-channel ADC ingress, DC-offset + I/Q imbalance correction enabled).
