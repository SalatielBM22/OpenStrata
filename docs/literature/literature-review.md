# Literature Review: Portable Multi-Vendor FPGA + Heterogeneous Host Hybrid SDR Architecture

* **Generated:** 2026-12-13
* **Review Type:** Scoping Review (with reproducible search protocol and confidence grading)
* **Search Window:** Foundational classics (1972–2018) + Recent state of the art (2019–2026)
* **Databases & Sources Queried:** arXiv, IEEE Xplore / DOI metadata (via Semantic Scholar / Crossref discovery), ACM Digital Library, Lacuna Research Search (OpenAlex / IEICE / Springer), Brazilian national repositories (Portal de Periódicos da CAPES, BDTD/IBICT, Biblioteca Digital da SBrT, Repositório Institucional UFSC, UnB, UNICAMP), and Official Vendor/Standard Bodies (Lattice, Espressif, Accellera, ARM, VITA, IEEE, ABNT).

---

## 1. Research Question

**Technical Scoping Framing (System / Method / Baseline / Evaluation Metric):**

* **System / Domain:** Hybrid superheterodyne Software-Defined Radio (SDR) combining an analog IF front-end (~41.25–45.75 MHz SAW passband), an FPGA digital down-converter (DDC), and heterogeneous software hosts (MCU RTOS + Linux SBCs).
* **Method / Intervention:** Bandpass undersampling + vendor-neutral SystemVerilog AXI4-Stream DDC (CORDIC NCO + exact-width Hogenauer CIC + compensation FIR + Gray CDC FIFO + SystemRDL 2.0 CSRs) coupled to a 5-layer Ports & Adapters `no_std` Rust DSP kernel (`embedded-hal` 1.0, lock-free SPSC DMA, VITA-49.2, optional `FutureSDR` flowgraph bridge).
* **Comparison Baseline:** Monolithic vendor-locked FPGA SDRs (hardcoded Xilinx/Altera/Gowin IPs), 1-bit LVDS IF comparators, and SDK-coupled firmware (C/C++ monoliths tied to a single MCU).
* **Evaluation Metrics:** Alias-free dynamic range (SFDR/SNR under clock jitter), fixed-point `0 LSB` parity against `>128-bit` oracles, FPGA LUT/DSP/BRAM utilization and $F_{\max}$ STA closure, host zero-allocation real-time determinism, and cross-vendor portability effort.

---

## 2. Search Strategy

Search strings were formulated in English (international databases) and Portuguese (Brazilian CAPES/BDTD/SBrT/university repositories) covering five intersecting pillars:
1. Bandpass undersampling & IF digitization for SDR.
2. Hardware-efficient FPGA DDC architectures (CORDIC NCO, CIC decimation, sharpening/compensation FIR, channelizers).
3. Heterogeneous & Rust-based SDR runtimes and hardware abstraction.
4. Real-time embedded/kernel modularity, CDC/RDC closure, and DMA/cache coherency.
5. Brazilian academic contributions on FPGA-based SDR modeling and HDL implementation.

---

## 3. Inclusion and Exclusion Criteria

* **Included:** Peer-reviewed journal/conference papers (IEEE, ACM, IEICE, Springer, SBrT), verified arXiv preprints (explicitly tagged `[Preprint]`), Brazilian graduate/undergraduate engineering theses/dissertations archived in institutional repositories (CAPES/BDTD/UFSC/UnB/UNICAMP), and normative engineering standards (IEEE, Accellera, ARM, ANSI/VITA, ABNT, JCGM).
* **Excluded:** Unverified blog claims without datasheet/equation backing, proprietary closed-source SDR codebases incompatible with `MIT OR Apache-2.0` clean-room design, and TX-only RF power amplifier literature (outside OpenStrata's RX-only scope).

---

## 4. Structured Evidence Extraction Table

| Study / Source | Type | Domain | Method / Architecture | Key Quantitative / Architectural Finding | Limitations / Caveats |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Mitola (1995)**, *IEEE Commun. Mag.* (`10.1109/35.393001`) | Primary / Foundational | SDR Architecture | Formalization of the software radio architecture & ADC placement tradeoffs | Establishes partitioning between analog RF/IF conversion and digital baseband processing based on ADC dynamic range and sampling rate. | Historical hardware assumptions; modern sub-sampling ADCs shift the boundary closer to IF/RF. |
| **Vaughan, Scott & White (1991)**, *IEEE TSP* | Primary (Peer-Reviewed) | Bandpass Sampling | Analytical derivation of uniform bandpass sampling constraints, noise folding & sensitivity | Proves minimum sampling rate is pathological under filter imperfections; derives valid Nyquist-zone intervals and noise-folding penalty. | Assumes ideal or specified preselector rejection; real SAW skirts require guard bands. |
| **Shanto (2026)**, `arXiv:2611.39349v1` | `[Preprint]` (arXiv) | Bandpass Undersampling SDR | Passive 433.92 MHz SDR ground station using 100 MS/s undersampling (9th Nyquist zone) | Confirms upright vs. inverted image rule $f_{\text{img}} = |f_c - m f_s|$, $k = \lfloor 2 f_c / f_s \rfloor + 1$; explicitly warns that omitting a preselector folds broadband noise from all Nyquist zones. | Preprint (not yet peer-reviewed); USRP N210 hardware, higher carrier frequency than 45 MHz IF. |
| **Hogenauer (1981)**, *IEEE TASSP* (`10.1109/TASSP.1981.1163535`) | Primary (Peer-Reviewed) | Multirate FPGA DSP | Cascaded Integrator-Comb (CIC) multiplierless decimator/interpolator | Derives exact bit-growth $W_{\text{cic}} = W_{\text{in}} + \lceil N\log_2(RM)\rceil$ enabling exact two's-complement wrap-around cancellation with zero multipliers. | Exhibits $\text{sinc}^N$ passband droop; requires low-rate compensation FIR for flat SDR passband. |
| **Kwentus, Jiang & Willson (1997)**, *IEEE TSP* | Primary (Peer-Reviewed) | CIC Compensation | Filter sharpening applied to CIC decimation filters | Improves passband flatness and aliasing attenuation without high-rate multipliers. | Increases equivalent filter length; for narrow IF windows, a short low-rate inverse-sinc FIR can be simpler. |
| **Meher et al. (2009)**, *IEEE TCAS-I* (`10.1109/TCSI.2009.2025803`) | Review / Primary | CORDIC VLSI/FPGA | 50-year synthesis of circular/hyperbolic CORDIC shift-add architectures | Pipelined circular CORDIC generates high-SFDR quadrature NCO/mixers (~96 dBc demonstrated on FPGA) using shift-add stages without BRAM LUT growth; highlights mandatory $1/K_n \approx 0.607253$ scaling. | Pipeline latency scales linearly with bit width; requires careful convergence-range quadrant mapping. |
| **Hao et al. (2023)**, *IEICE Trans. Fund.* (`10.1587/transfun.2022eap1166`) | Primary (Peer-Reviewed, Lacuna) | SDR Digital Channelizer | Cascaded complementary filter bank + multiplexer stitching array | Reduces multiplication count by ~8× vs. DFTFB (75 vs. 588 mults) and ~13× vs. MPRFB (972) with ~−50 dB stopband attenuation and dynamic non-uniform reconfiguration. | Simulation-focused; power-of-two channel constraints; future work noted for full FPGA silicon validation. |
| **Volz, Koch & Bloessl (2023)**, *ACM MobiCom* (`10.1145/3570361.3614084`) | Primary (Peer-Reviewed Demo) | Heterogeneous Rust SDR | `FutureSDR` async Rust runtime + dynamic FPGA offload (ZCU111, desktop, WASM) | Demonstrates one portable Rust SDR receiver executing across laptop, browser/WASM, and FPGA SoC with custom zero-copy accelerator buffers. | Targets `std` hosts (Linux/WASM/desktop), not `no_std` MCUs directly — motivates OpenStrata's `no_std` `SignalStage` core + `FutureSDR` adapter on SBCs. |
| **Cummings (2002, 2008)**, *SNUG* | Primary (Industry Standard) | FPGA CDC / Async FIFO | Gray-code pointer comparison & synchronizer MTBF design | Establishes canonical multi-bit CDC asynchronous FIFO architecture preventing metastability and pointer skew across independent clock domains. | Requires disciplined `.sdc`/`.lpf` timing constraints (`set_max_delay` / false-path scoping) and reset synchronization. |
| **Parhi (1999)**, *Wiley* | Canonical Monograph | VLSI DSP Microarchitecture | Iteration bound $T_\infty$, retiming, folding/unfolding, systolic arrays | Provides exact mathematical bounds for trading FPGA DSP slices against throughput along the PPA Pareto frontier. | Requires translating abstract dataflow graphs to vendor-inferred registered DSP templates. |
| **Parnas (1972); Cockburn (2005); Ousterhout (2018); Evans (2003)** | Primary / Canonical | Systems Architecture | Information hiding, Ports & Adapters, Deep Modules, Ubiquitous Language | Prevents god-files, SDK lock-in, and vocabulary drift across multi-target systems. | Demands upfront contract governance before implementation speedups. |
| **Wilhelm et al. (2008)**, *ACM TECS* (`10.1145/1347375.1347389`) | Survey (Peer-Reviewed) | Hard Real-Time WCET | Formal separation of static WCET bounds from empirical cycle profiling | Demonstrates why empirical measurements cannot certify hard real-time upper bounds on cached/pipelined processors. | Static WCET tools rarely support complex modern SoCs (ESP32-P4/ARMv9), so empirical histograms must be labeled distinctly. |
| **Franz (2026)**, *UFSC* (Brazil) | National Academic (TCC, UFSC) | Python-to-HDL FPGA SDR | Modeling SDR chains in Python and implementing HDL on FPGA | Validates the Python golden-model $\to$ HDL FPGA verification workflow in Brazilian engineering education/research. | Undergraduate thesis scope; single-board focus without multi-vendor FuseSoC/SystemRDL abstraction. |
| **Lima (2006)**, *UnB* (Brazil) | National Academic (Dissertation, UnB) | Reconfigurable SDR Architecture | Architectural analysis of reconfigurability in SDR mobile communication systems | Establishes foundational Portuguese terminology and layered hardware/software partitioning for reconfigurable SDRs in Brazil. | Pre-dates modern Rust `no_std` and open-source ECP5 FPGA toolchains. |
| **Rigo (2019)**, *UFSC* (Brazil) | National Academic (M.Sc., UFSC) | High-Speed PCB & FPGA SDR | High-speed PCB design rules, signal integrity, and FPGA constraints for SDR/spaceborne systems | Reinforces transmission-line impedance control, continuous return planes, and clock integrity for FPGA-based SDR boards. | Targeted at radiation-tolerant FPGA; physical PCB SI rules transfer directly to OpenStrata's ADC/IF interconnect. |

---

## 5. Thematic Synthesis (Confidence-Graded)

### Theme A — IF Bandpass Undersampling vs. Direct Sampling (`High Confidence`)
Replicated analytical theory (Vaughan et al., 1991) and recent empirical SDR testbeds (Shanto, 2026 `[Preprint]`) agree that sampling a SAW-filtered ~41.25–45.75 MHz IF at 36–40 MSPS inside the 3rd Nyquist zone is mathematically sound, avoids spectral inversion ($k = 3$ odd), and dramatically eases FPGA timing closure. However, **two physical hazards are non-negotiable**: (1) broadband out-of-band noise folding unless suppressed by the SAW + post-SAW LNA stage, and (2) aperture clock jitter sensitivity at 45 MHz, which disqualifies internal FPGA PLLs as ADC clock sources.

### Theme B — Hardware-Efficient Vendor-Neutral DDC (`High Confidence`)
Combining a pipelined circular CORDIC NCO (Meher et al., 2009) with an exact-width Hogenauer CIC decimator (Hogenauer, 1981) and a low-rate inverse-sinc / VSB compensation FIR is the canonical, multiplier-economical FPGA DDC topology. For future multi-channel upgrades on larger FPGAs, cascaded complementary filterbanks with multiplexer stitching (Hao et al., 2023) offer ~8× multiplier savings over DFT filterbanks (`Medium Confidence`, pending FPGA silicon verification).

### Theme C — Heterogeneous Portable Rust SDR Software (`Medium-to-High Confidence`)
`FutureSDR` (Volz, Koch & Bloessl, 2023) proves that Rust provides memory-safe, zero-copy SDR execution across desktop, WebAssembly, and FPGA SoCs. However, `FutureSDR` targets `std` environments and does not directly execute on `no_std` microcontrollers or FreeRTOS DSP tasks. OpenStrata resolves this gap by placing pure, allocation-free `SignalStage` kernels in `no_std` Rust (`crates/sdr-dsp`) with static enum dispatch on MCUs (`ESP32-P4`, `STM32`) and a thin `FutureSDR` adapter on Linux SBCs (`Orange Pi RV2`, `Orange Pi 6 Plus`, `Rockchip RK3588`).

### Theme D — Contract-First Register & Multi-Vendor FPGA Tooling (`High Confidence`)
Manual synchronization of CSR offsets between Verilog and C/Rust is a primary source of integration bugs. Adopting Accellera SystemRDL 2.0 (`PeakRDL`) alongside AMBA AXI4-Stream (`IHI 0051B`) and `FuseSoC`/`Edalize` aligns OpenStrata with verified ASIC/FPGA portability practices while keeping 100% open-source simulation (`Verilator`/`Cocotb`), formal proof (`SymbiYosys`), and synthesis (`Yosys`/`nextpnr-ecp5`) on the primary `iCESugar-Pro v1.3` target.

---

## 6. Identified Research & Engineering Gaps (OpenStrata's Contribution Space)

1. **Unified `no_std` MCU + Linux SBC + Multi-Vendor FPGA Reference Stack:** Existing open-source SDR stacks either target PC/Linux (`GNU Radio`, `FutureSDR`) or lock gateware to one FPGA vendor (`USRP`/`RFNoC`, `Red Pitaya`, `Hermes-Lite`). OpenStrata bridges this gap under permissive `MIT OR Apache-2.0` licensing.
2. **ESP32-P4 Rev 1.3 Practical Engineering Path:** Documenting clean Ports & Adapters isolation around ESP-IDF (`CONFIG_ESP32P4_SELECTS_REV_LESS_V3=y`) solves a concrete 2026 ecosystem fracture created by `esp-hal` dropping pre-v3.0 silicon.
3. **Metrological Bit-Exactness in Amateur/Academic Hybrid SDRs:** Most hobbyist/academic FPGA SDR designs validate visually via waterfall plots rather than enforcing `0 LSB` RTL vs. `>128-bit` quantized-input oracles and BMOA attribution.

---

## 7. Reproducible Search Log

| Database / Source | Date Searched | Query String | Scope / Filters | Outcome |
| :--- | :---: | :--- | :--- | :--- |
| **arXiv (via Web)** | 2026-12-13 | `site:arxiv.org "bandpass sampling" OR "undersampling" "software defined radio" OR "digital down converter"` | All years, English | Retrieved `arXiv:2611.39349v1`, `arXiv:2608.16151v1` |
| **arXiv (via Web)** | 2026-12-13 | `site:arxiv.org "CIC filter" OR "cascaded integrator-comb" compensation FPGA SDR` | All years, English | Retrieved `arXiv:2611.09461v1`, `arXiv:2008.12404v1`, `arXiv:1605.03505v1` |
| **Lacuna Research Search** | 2026-12-13 | `software defined radio FPGA digital down converter DSP` & `FutureSDR OR channelizer CIC CORDIC` | ML/AI & OpenAlex indexed papers | Retrieved Hao et al. (2023, IEICE, DOI `10.1587/transfun.2022eap1166`) + inspected full paper context |
| **IEEE / ACM / Semantic Scholar** | 2026-12-13 | Exact title + DOI queries for Mitola (1995), Vaughan (1991), Hogenauer (1981), Kwentus (1997), Meher (2009), Volz/Koch/Bloessl (2023) | Peer-reviewed primary papers | Verified DOIs, volumes, pages, and authors |
| **CAPES / BDTD / SBrT / UFSC / UnB / UNICAMP** | 2026-12-13 | `"Rádio Definido por Software" FPGA` + `"filtro CIC" OR "subamostragem"` across Brazilian institutional repositories | Portuguese, Brazil | Verified UFSC (Franz 2026; Rigo 2019), UnB (Lima 2006), UNICAMP FT, SBrT Digital Library |
| **GitHub MCP (`wuxx/icesugar-pro`)** | 2026-12-13 | Repository tree + `.lpf` code search + schematic/doc inventory | Official Muse Lab board repo | Verified `LFE5U-25F-6BG256C`, `P6` 25 MHz clock, `B9`/`A9` UART, `A11`/`B11`/`A12` LED, official PDFs |
| **Context7 MCP** | 2026-12-13 | `embedded-hal` 1.0 (`I2c`, `SpiDevice`) & `linux-embedded-hal` (`I2cdev`, `SpidevDevice`) | Official crate docs | Verified exact trait signatures and bus-sharing patterns |
