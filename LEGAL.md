# Legal, Regulatory Scope & Liability Notice (`LEGAL.md`)

> **Status:** `[WIP, Work In Progress]` — Normative Legal & Regulatory Governance Policy

*(Este documento contém a política oficial de escopo legal, conformidade regulatória e isenção de responsabilidade do projeto **OpenStrata**, apresentada em inglês e português para clareza internacional e nacional.)*

---

## 1. Scientific & Educational Purpose (Low-BOM DSP Research)

**OpenStrata** is an open-source, academic, and experimental engineering project dedicated strictly to studying the mathematical, numerical, and architectural limits of **Digital Signal Processing (DSP)**, **multi-vendor FPGA gateware**, and **portable embedded software** using low-cost, commodity, or salvaged off-the-shelf hardware (**Low-BOM — Bill of Materials**).

Its sole intended purpose is **lawful scientific research, education, metrological experimentation, and public-spectrum observation** (such as commercial FM broadcasts, amateur radio bands, public meteorological satellite downlinks like NOAA APT/LRPT, and unlicensed ISM telemetry).

---

## 2. Hard Technical & Architectural Safeguards (Receive-Only)

To prevent accidental or malicious interference with telecommunications infrastructure, OpenStrata enforces three structural engineering boundaries:

1. **Strictly Passive Receive-Only (RX-Only) Architecture:**
   * OpenStrata has **no radio-frequency transmit (TX) path**, no RF power amplifiers, no transmit upconverters, and no software/gateware routines capable of generating, radiating, spoofing, replaying, or jamming RF signals.
   * All analog front-end documentation (`hardware/`) and FPGA/MCU signal chains (`rtl/`, `crates/`) are strictly unidirectional (`Antenna -> Tuner/ADC -> DDC -> Host DSP`).
2. **Zero Cryptanalysis or Access-Control Circumvention:**
   * OpenStrata contains **no** encryption-breaking, key-recovery, authentication-bypass, or restricted-protocol exploitation tools. Supported demodulators are standard open physical-layer waveforms (WFM, NFM, AM, SSB, and open educational/telemetry modulation schemes).
3. **Unintentional Radiation & EMC Hygiene:**
   * Because superheterodyne tuners contain an internal Local Oscillator (LO), OpenStrata's hardware guidelines mandate keeping the original metallic RF shielding cans intact and bonded to a continuous ground ring (`hardware/README.md`) to prevent spurious LO leakage or electromagnetic interference (EMI) to nearby receivers.

---

## 3. Regulatory Compliance & User Responsibility (Brazil & International)

* **Distinction Between Passive Reception and Active Transmission:** Under international ITU Radio Regulations and national telecommunications frameworks — including **ANATEL** regulations and **Brazilian Law No. 9.472/1997 (*Lei Geral de Telecomunicações*)** in Brazil, **FCC** rules in the United States, and **ETSI/RED** directives in the European Union — **active RF transmission** or operation of intentional radiators requires regulatory type-approval (*homologação*) and spectrum licensing, whereas passive receive-only experimentation using standard commercial/salvaged consumer receiver parts does not radiate RF energy when properly shielded.
* **Telecommunications Secrecy & Privacy Laws:** Users are solely responsible for ensuring that their reception, recording, and processing of radio signals comply with all applicable laws in their jurisdiction, including statutes protecting private or confidential communications (such as **Brazilian Law No. 9.296/1996** and **Brazilian Penal Code Art. 154-A**), aviation/maritime safety regulations, and local amateur-radio rules.
* **Strict Prohibition of Malicious Modification:** Downstream users are strictly prohibited from modifying OpenStrata to build transmitters, jammers, spoofers, IMSI/cell-site interceptors, or tools designed to disrupt, degrade, or intrude upon public or private telecommunications infrastructure.

---

## 4. Contributor Governance (Zero-Tolerance Policy)

Any pull request, issue, or external contribution proposing RF transmission (TX), jamming, spoofing, signal replay, or cryptographic circumvention will be **rejected and closed immediately**.

---

## 5. Disclaimer of Warranty, Limitation of Liability & Non-Endorsement

In addition to the warranty disclaimers and limitation-of-liability clauses of **Mozilla Public License 2.0 (`MPL-2.0`)**, **CERN Open Hardware Licence v2 — Weakly Reciprocal (`CERN-OHL-W-2.0`)**, and **Apache License, Version 2.0 (`Apache-2.0`)** (see [LICENSING.md](LICENSING.md)):

* **English Notice:** *OpenStrata (including all specifications, schematics, RTL gateware, firmware, and software) is provided strictly **"AS IS"**, without warranty of any kind, express or implied, for lawful educational, scientific, and experimental DSP research only. The author and maintainers (`SalatielBM22` and contributors) do not authorize, endorse, or support any unlawful use, unauthorized RF transmission, interference with telecommunications infrastructure, or violation of privacy or spectrum regulations. To the maximum extent permitted by applicable law, the author and maintainers assume zero responsibility or liability for any hardware built from these specifications, any downstream modifications, or any actions performed by third-party users.*
* **Aviso Legal em Português (Brasil):** *O projeto **OpenStrata** (incluindo todas as especificações, esquemáticos, gateware RTL, firmware e software) é disponibilizado estritamente **"NO ESTADO EM QUE SE ENCONTRA" ("AS IS")**, sem garantias de qualquer natureza, exclusivamente para fins lícitos de pesquisa científica, estudo acadêmico e experimentação em processamento digital de sinais (DSP) com hardware de baixo custo (Low-BOM). O autor e os mantenedores (`SalatielBM22` e colaboradores) não autorizam, endossam nem prestam suporte a qualquer uso ilícito, transmissão de radiofrequência não autorizada, interferência em infraestrutura de telecomunicações ou violação de sigilo das comunicações e normas da ANATEL ou demais órgãos reguladores. Na extensão máxima permitida pela legislação aplicável, o autor e os mantenedores isentam-se integralmente de qualquer responsabilidade civil, administrativa ou penal decorrente de montagens físicas, modificações derivadas ou atos praticados por terceiros.*
