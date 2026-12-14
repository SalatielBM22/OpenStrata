# Legal Notice, Regulatory Scope & Author Liability Protection (`LEGAL.md`)

> **Status:** `[WIP, Work In Progress]` — Normative Legal & Regulatory Scope Baseline  
> **Author & Maintainer:** Salatiel Mangabeira Barbosa Matos (`SalatielBM22`)  
> **License:** Dual-licensed under **`MIT OR Apache-2.0`** (see [`LICENSE-MIT`](LICENSE-MIT), [`LICENSE-APACHE`](LICENSE-APACHE), and [`NOTICE`](NOTICE)).

---

## 1. Educational, Scientific & Low-Cost BOM Research Purpose

**OpenStrata** is an independent, non-commercial, academic and scientific engineering research project created solely to study the theoretical and practical limits of **Digital Signal Processing (DSP)**, **multi-vendor FPGA gateware**, and **real-time embedded software** implemented on low-cost, salvaged, and off-the-shelf components (*Bill of Materials — BOM*).

All architectures, schematics, hardware notes, gateware, and software specifications in this repository are published strictly for:
* Academic study and engineering education in telecommunications, electronics, and numerical signal processing;
* Reproducible scientific benchmarking against high-precision mathematical oracles (`>128-bit`);
* Laboratory reception of open, unencrypted, publicly accessible signals and local signal-generator testbeds.

---

## 2. Strictly Passive Receive-Only (RX-Only) Architecture

OpenStrata is designed **exclusively as a passive radio receiver (RX-only)**:

* **Zero RF Transmission Capability:** The architecture contains no RF transmitter stages, no power amplifiers, no RF modulation/upconversion chains, and no antenna transmission paths.
* **No Jamming, Spoofing, or Injection:** OpenStrata is neither designed nor intended to transmit electromagnetic energy, jam frequencies, spoof navigation/telemetry signals, or inject signals into any wired or wireless network.
* **Unintentional Local Oscillator (LO) Radiation Containment:** Any superheterodyne receiver contains an internal local oscillator ($f_{\text{LO}} = f_{\text{RF}} \pm f_{\text{IF}}$). Experimenters replicating bench prototypes MUST keep metallic RF tuner shields intact, maintain continuous ground rings, and avoid unshielded high-gain antenna connections on modified tuners so incidental LO leakage remains negligible and within restricted-radiation limits (such as **ANATEL Resolução nº 680/2017** in Brazil and **FCC Part 15 Subpart B** in the United States).

---

## 3. Regulatory Compliance & Prohibited Uses

Electro-magnetic spectrum usage and telecommunications privacy are strictly regulated by national and international law. **By accessing, downloading, building, modifying, or running any artifact from OpenStrata, the user agrees to comply strictly with all applicable laws in their jurisdiction.**

Specifically, users are **strictly prohibited** from deploying OpenStrata or any derivative work to:

1. **Interfere with Telecommunications or Critical Infrastructure:** Transmit unauthorized radio-frequency signals, cause harmful interference, or disrupt licensed broadcasting, aviation, maritime, emergency, defense, or public telecommunications services (cf. in Brazil: *Lei Geral de Telecomunicações* — **Lei nº 9.472/1997**, Arts. 70 and 183; *Código Penal Brasileiro*, **Art. 266**; and **ANATEL** regulations).
2. **Intercept, Decrypt, or Divulge Private Communications:** Intercept, record, decrypt, bypass cryptographic or access controls, or disclose private, confidential, or non-public point-to-point voice, data, or telematic communications (cf. in Brazil: *Constituição Federal*, **Art. 5º, XII**; **Lei nº 9.296/1996**; **Lei nº 9.472/1997**, Art. 72; and *Lei Geral de Proteção de Dados — LGPD*, **Lei nº 13.709/2018**).
3. **Permitted Reception Scope:** Reception must be restricted exclusively to:
   * Local laboratory signal generators, coaxial loopbacks, and synthetic digital test vectors;
   * Publicly broadcast, unencrypted transmissions intended for general reception (e.g., commercial FM broadcast, open meteorological satellite downlinks such as NOAA APT/LRPT, open amateur radio beacons/transmissions where permitted by local law, and open scientific/educational ISM telemetry).

---

## 4. Disclaimer of Liability, Assumption of Risk & User Responsibility

This notice supplements (and does not restrict the open-source permissions granted under) Sections 7 and 8 of the **Apache License, Version 2.0** ([`LICENSE-APACHE`](LICENSE-APACHE)) and the warranty disclaimer of the **MIT License** ([`LICENSE-MIT`](LICENSE-MIT)):

1. **"AS IS" Provision:** All documentation, schematics, hardware bills of materials, RTL gateware, and software are provided **"AS IS"**, without warranties or conditions of any kind, express or implied, including fitness for a particular purpose, electromagnetic compatibility (EMC), regulatory homologation, or non-infringement.
2. **No Regulatory Certification:** OpenStrata is an experimental research design and is **not** a homologated or certified telecommunications product (neither certified by ANATEL, FCC, CE, nor any other regulatory agency).
3. **Sole Operator Responsibility & Indemnification:** The author (`Salatiel Mangabeira Barbosa Matos` / `SalatielBM22`) designs and publishes this work solely for lawful scientific and educational research and **explicitly repudiates any unlawful, malicious, or unauthorized use**. Any person or entity that assembles hardware, modifies code, connects antennas, or operates a system based on OpenStrata assumes **100% of the technical, civil, administrative, and criminal responsibility** for their actions and agrees to hold the author and contributors harmless from any claims, penalties, damages, or legal proceedings arising from misuse or non-compliance with applicable laws.

---

## 5. Resumo em Português — Escopo Legal, Uso Científico e Isenção de Responsabilidade

* **Finalidade Exclusivamente Científica e Educacional:** O **OpenStrata** é um projeto de pesquisa acadêmica e engenharia voltado exclusivamente ao estudo dos limites matemáticos e práticos de **Processamento Digital de Sinais (DSP)**, **FPGAs** e **microcontroladores** utilizando componentes eletrônicos de baixo custo (*Bill of Materials — BOM*).
* **Arquitetura Estritamente Passiva (Somente Recepção — RX-Only):** O projeto **não possui** etapa de transmissão de radiofrequência (TX), amplificadores de potência, injeção de sinais ou capacidade de bloqueio (*jamming*). Destina-se apenas à recepção passiva de sinais abertos, públicos e não criptografados (radiodifusão FM comercial, radioamadorismo em modo de escuta, satélites meteorológicos abertos e bancadas de teste em laboratório).
* **Conformidade Legal (ANATEL / Legislação Brasileira):** É estritamente vedado utilizar qualquer derivado deste repositório para transmitir em radiofrequência sem outorga/homologação, causar interferência em serviços de telecomunicações ou infraestrutura crítica (**Lei nº 9.472/1997**, Arts. 70 e 183; **Código Penal**, Art. 266), ou interceptar, quebrar criptografia ou divulgar comunicações privadas de terceiros (**Constituição Federal**, Art. 5º, XII; **Lei nº 9.296/1996**; **LGPD — Lei nº 13.709/2018**).
* **Isenção Total de Responsabilidade do Autor:** O autor (**Salatiel Mangabeira Barbosa Matos / SalatielBM22**) fornece o material **"NO ESTADO EM QUE SE ENCONTRA" (*AS IS*)**, exclusivamente para fins lícitos de pesquisa e ensino, repudiando qualquer uso indevido. Todo e qualquer usuário ou terceiro que montar hardware ou executar software derivado deste projeto assume integral e exclusiva responsabilidade civil, administrativa e penal pelo cumprimento das normas da **ANATEL** e da legislação vigente.
