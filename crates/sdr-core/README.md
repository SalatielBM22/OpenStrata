# `crates/sdr-core/` — Layer 0 & 1 Contracts, Vocabulary & Ports `[WIP]`

* **Attributes:** `#![no_std]`, `#![forbid(unsafe_code)]`.
* **Planned Responsibilities:**
  * Validated physical newtypes (`FrequencyHz`, `SampleRateHz`, `GainDb`, `NyquistZone`, `IqSample<T>`).
  * Canonical `#[non_exhaustive]` error types implementing `core::error::Error`.
  * Minimal versioned port traits: `RfFrontend`, `DdcEngine`, `IqStreamSource`, `ControlBus`, `SignalStage<In, Out>`.
  * Wire framing wrappers for **ANSI/VITA 49.2-2017** (`vita49`) and **Postcard** control packets.
