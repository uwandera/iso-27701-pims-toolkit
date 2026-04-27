# BR-3 — Digital Sovereignty and Free, Prior and Informed Consent (CPLI)

| Field | Detail |
|-------|--------|
| **Document ID** | PIMS-BR-ANNEX-BR3-001 |
| **Version** | 1.0 |
| **Date** | April 2026 |
| **Owner** | DPO + Comitê de Soberania de Dados |
| **Classification** | Public |
| **Standard** | ISO/IEC 27701:2025 (A.7.5.1, A.8.3.x) + LGPD Art. 7º, 11, 18 + ILO Convention 169 (Art. 6, 7) + UN Declaration on the Rights of Indigenous Peoples (UNDRIP) Arts. 18, 19, 31 + Constituição Federal Art. 231–232 + Decreto 10.088/2019 + Estatuto da Igualdade Racial |

---

## 1. Background

LGPD treats consent as an **individual** legal institute (Art. 7º I, Art. 8º).
This is appropriate for most processing but **insufficient** for data of
**povos e comunidades tradicionais (PCT)** — indigenous peoples, quilombolas,
ribeirinhos, comunidades de terreiro, ciganos, faxinalenses, pescadores
artesanais, povos das águas e das florestas.

For these communities, **ILO Convention 169** (ratified by Brazil and
internalised by Decreto 10.088/2019) and **UNDRIP** (endorsed by Brazil)
require **collective, free, prior and informed consent (CPLI)** — *Consentimento
Prévio Livre Informado* — for any decision *affecting* the community,
including decisions about how their data is collected, processed, transferred
or disclosed.

CPLI is **not** a sum of individual consents. It is a collective deliberation
by the community, expressed through its **own** legitimate representation
(council of elders, conselho de caciques, *quilombo* assembly, etc.) — never
imposed from outside the community. A community may choose to delegate
representation to a federation (APIB for indigenous peoples, CONAQ for
quilombolas) but the choice of representation is itself a manifestation of
self-determination.

This annex defines the controls necessary to implement CPLI within an
ISO/IEC 27701:2025 PIMS.

---

## 2. Concept of *Soberania Digital*

**Soberania Digital** (digital sovereignty) here refers specifically to the
collective right of PCT to **govern**:

| Right | Description |
|-------|-------------|
| **Cognitive** | Decide what knowledge of the community can be coded into digital systems; reject extraction of sacred knowledge |
| **Territorial** | Decide what data about the community's territory (georeferenced, ecological, cultural) can be collected; refuse aerial / satellite mapping for non-community purposes |
| **Linguistic** | Decide whether the community's language is digitised, by whom and for what; protection of intangible cultural heritage |
| **Genetic** | Decide whether genetic / biometric data of community members is collected (esp. in health research) |
| **Identitary** | Decide how the community is *named* and *categorised* in databases (self-identification overrides external classification) |
| **Memorial** | Decide what historical record (e.g. registros de violências, processos de regularização) is digitised, anonymised or sealed |

These rights are **not** transferable to individual data subjects' consent —
an individual quilombola cannot consent on behalf of the *quilombo*.

---

## 3. When is CPLI required?

CPLI is **required** (in addition to or in lieu of individual consent under
LGPD Art. 8º) when **any** of the following is true:

| # | Trigger | Examples |
|---|---------|----------|
| CPLI-1 | Processing of identifiable PCT data at scale | Cadastro de famílias indígenas; cadastro Quilombolas RA; censo populacional desagregado |
| CPLI-2 | Processing of community-level data | Limites territoriais, resultados de assembleias, relatórios antropológicos |
| CPLI-3 | Processing of genetic / biometric data of community members | Health studies, biometric IDs |
| CPLI-4 | Processing of cultural / linguistic / cosmological knowledge | Linguistic corpora, oral histories, sacred geography |
| CPLI-5 | Decisions affecting community access to public services | Health, education, social assistance |
| CPLI-6 | Cross-border transfer of any of the above | Cooperation agreements, academic publications, international research |
| CPLI-7 | Use of community data to train AI/ML systems | Especially when outputs may be applied back to the community |

---

## 4. CPLI process

CPLI is **not** a checkbox. It is a process that the data controller must
**enable**, not control. The following steps are mandatory:

### 4.1 Identification of legitimate representation

| Step | Requirement |
|------|-------------|
| C1 | Identify the legitimate representation of the affected community(ies). For indigenous peoples this may be the *cacicado*, *associações* or federations like APIB / FOIRN / Hutukara. For quilombolas, the *associação quilombola* and CONAQ. The data controller does **not** appoint representation. |
| C2 | Recognise that legitimate representation may be **multiple** (community council + federation + traditional spiritual authority) and the community decides which voices speak for it. |
| C3 | Where there is ambiguity or conflict in representation, **defer** the decision until the community resolves internally. Do not select. |

### 4.2 Information sharing (the *informed* in CPLI)

| Step | Requirement |
|------|-------------|
| C4 | Provide the community with a written description of the proposed processing in **the community's language(s)** wherever possible — at minimum in Portuguese using accessible vocabulary. |
| C5 | Disclose: purpose, all parties who will access data, retention period, transfer destinations (incl. cross-border), risks identified, mitigation measures, **and** alternatives that involve less or no data collection. |
| C6 | Allow time — **prior** in CPLI means the community has had time to deliberate without pressure (the controller's deadlines are irrelevant to this clock). |
| C7 | Make a real interlocutor available for questions, ideally for an in-person meeting in the territory. |

### 4.3 Free deliberation (the *free* in CPLI)

| Step | Requirement |
|------|-------------|
| C8 | The community deliberates **using its own decision-making processes** (assembleias, conselhos, rituais). The controller does **not** observe the deliberation unless invited. |
| C9 | The controller does **not** offer payment / benefits conditional on consent — that violates *free*. Compensation for community time spent in consultation is acceptable. |
| C10 | The community may consult external advisers (lawyers, antropólogos, MPF, FUNAI, INCRA, Fundação Cultural Palmares, MPI). |
| C11 | The community may agree to part of the processing and refuse other parts. The controller must accept partial consent. |

### 4.4 Recording the decision

| Step | Requirement |
|------|-------------|
| C12 | Record the community's decision in **its preferred form**: ata da assembleia, gravação em vídeo, declaração formal assinada por representantes designados. |
| C13 | Record the **scope** of consent: purposes, durations, parties, data categories. Anything outside scope requires re-consent. |
| C14 | Record the right to **revoke**: the community can withdraw consent at any time, triggering deletion or sealing of the data subject to a transition plan. |

### 4.5 Living consent

| Step | Requirement |
|------|-------------|
| C15 | CPLI is **renewable** — at least every 2 years for ongoing processing, or whenever purposes change. |
| C16 | The community has a **right to monitor** how its data is processed: provide a community-accessible dashboard or quarterly report. |
| C17 | Breaches of community data trigger **immediate** notification to the community and to APIB/CONAQ/FUNAI/Fundação Palmares (depending on community type), in addition to ANPD. |

---

## 5. Mandatory controls (PIMS extensions)

| Control | Requirement |
|---------|-------------|
| **BR-3.1** | Maintain a register of `ComunidadeTradicional` records: identification, location, designated representation, contact protocol, language preferences |
| **BR-3.2** | Maintain a register of `DadosSoberania` records: scope of CPLI obtained, purposes, retention, parties, status (active / paused / revoked) |
| **BR-3.3** | Implement a CPLI workflow that enforces §4 — no processing of PCT data without an active CPLI record matching the purpose |
| **BR-3.4** | Implement a `ConselhoComunitario` (or equivalent) workflow with binding review power over decisions affecting the community |
| **BR-3.5** | Implement a community-facing dashboard or report — at minimum quarterly — describing data processed, decisions taken, incidents |
| **BR-3.6** | Implement breach notification to community + APIB/CONAQ/FUNAI/Fundação Palmares — separate workflow from generic ANPD notification |
| **BR-3.7** | Apply territorial generalisation (k-anonymity ≥ 5) when publishing aggregated data that may identify individuals in small territories |
| **BR-3.8** | Apply purpose binding more strictly than LGPD baseline: **no processing for "compatible" purposes** beyond CPLI scope without re-consent |

---

## 6. Mapping to ISO/IEC 27701:2025

| ISO 27701:2025 control | BR-3 application |
|-----------------------|-----------------|
| A.7.2.3 / A.7.2.4 — Consent (obtain / record) | §4 — replaced by CPLI workflow for PCT data |
| A.7.5.1 — Basis for transfer to third parties | C5 + CPLI-6 — disclosure subject to CPLI |
| A.7.4.1 — De-identification | BR-3.7 — territorial generalisation |
| A.8.3.1 — Withdraw consent | C14 — collective revocation |
| A.8.3.2 — Consent refresh (2025) | C15 — biennial renewal |
| §4.2 — Interested parties | APIB, CONAQ, FUNAI, Fundação Palmares, FOIRN, Hutukara, MPI, MPU |
| §8.5 — Breach response | BR-3.6 — additional notification track |

---

## 7. Distinction from individual LGPD consent

| Aspect | Individual consent (LGPD Art. 8º) | CPLI (ILO 169 + UNDRIP) |
|--------|----------------------------------|------------------------|
| Subject | Individual | Community as collective |
| Form | Free, expressed, specific, informed | Free, prior, informed, collective |
| Granularity | Per processing activity | Per *scope* — may cover multiple activities |
| Revocation | Individual | Collective decision |
| Compatible purposes | Permitted under LGPD | **Not permitted** — strict purpose binding |
| Transferability | None | None |
| Time horizon | Indefinite (revocable) | Renewable (typically biennial) |
| Burden of proof of validity | Controller | Controller |
| Failure mode | Tratamento sem base legal | **Plus** violation of indigenous rights — international human rights consequences |

---

## 8. Reference: SGPI implementation

```
backend/app/models/comunidade_tradicional.py   # ComunidadeTradicional
backend/app/models/dados_soberania.py          # DadosSoberania (CPLI scope)
backend/app/routers/comunidades_tradicionais.py
backend/app/routers/dados_soberania.py         # POST /api/v1/soberania/dados/{id}/cpli
                                                # POST /api/v1/soberania/dados/{id}/revogar-cpli
backend/app/models/conselho_comunitario.py     # ConselhoComunitario
```

Each `DadosSoberania` record links to a `ComunidadeTradicional` and an active
CPLI record; processing is gated server-side on CPLI being active for the
specific purpose requested.

---

*ISO/IEC 27701:2025 PIMS Toolkit · Annex BR-3 · v1.0*
