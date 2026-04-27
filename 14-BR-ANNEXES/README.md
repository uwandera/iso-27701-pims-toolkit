# Brazilian Annexes — ISO/IEC 27701:2025 PIMS Toolkit Extensions

| Field | Detail |
|-------|--------|
| **Document ID** | PIMS-BR-ANNEX-README-001 |
| **Version** | 1.0 |
| **Date** | April 2026 |
| **Owner** | DPO / Privacy Programme Manager |
| **Classification** | Public |
| **Standard** | ISO/IEC 27701:2025 + LGPD (Lei 13.709/2018) + ECA Digital + ADPF 722/STF + ILO Convention 169 + UN Declaration on the Rights of Indigenous Peoples (UNDRIP) Art. 31 |

---

## 1. Purpose

This folder extends the **jurisdiction-neutral** body of the toolkit (cláusulas
4–10 + Annexes A/B) with three **Brazil-specific annexes** that address risks,
controls and procedures not covered by GDPR/UK GDPR/UAE PDPL/CCPA/HIPAA/DPDPA
mappings:

| # | Annex | Why it exists |
|---|-------|---------------|
| **BR-1** | [ADPF 722 / OSINT Limits](BR-1-ADPF-722-OSINT-LIMITS.md) | Brazilian constitutional limits on intelligence collection from public sources — no equivalent in any other jurisdiction. |
| **BR-2** | [Racialized DPIA](BR-2-RACIALIZED-DPIA.md) | LGPD Art. 38 + arcabouço antirracista — DPIA must include racial, territorial and generational disparate-impact analysis when vulnerabilized populations are involved. |
| **BR-3** | [Digital Sovereignty / CPLI](BR-3-DIGITAL-SOVEREIGNTY-CPLI.md) | ILO 169 + UNDRIP — *collective* free, prior and informed consent for data of indigenous, quilombola and traditional communities, distinct from individual consent. |

These annexes are **add-ons**, not substitutes — they coexist with Annex A/B
and reference specific Annex A controls (notably A.7.2.5 DPIA, A.7.5.x
disclosure, A.8.2.6 automated decisions) that they refine for the Brazilian
context.

## 2. When to apply

Apply BR annexes when **any** of the following is true:

- The organisation processes PII of Brazilian data subjects under LGPD
  jurisdiction.
- The organisation conducts intelligence / OSINT operations on public Brazilian
  data sources.
- The organisation processes data about racial / ethnic origin (LGPD Art. 5º
  II + Art. 11 — *dados pessoais sensíveis*) at scale or for decisions that
  may produce disparate impact.
- The organisation processes data about indigenous, quilombola, ribeirinho or
  any *povo / comunidade tradicional* (PCT) — even if individual consent has
  been obtained, **collective** CPLI may still be required.
- The organisation processes data about children/adolescents under the **ECA
  Digital** (Estatuto da Criança e do Adolescente — Lei 8.069/1990, atualizada
  pela Lei 14.811/2024).

## 3. How these annexes fit the PIMS lifecycle

| PIMS Clause | BR annex touchpoint |
|-------------|--------------------|
| 4.1 Context | BR-1: identify whether OSINT operations are in scope. BR-3: identify whether PCT data is processed. |
| 4.2 Interested parties | BR-3: indigenous, quilombola, ribeirinho, terreiro communities are *interested parties*; APIB, CONAQ, FUNAI, Fundação Cultural Palmares, MPI, MPU, ANPD must appear in the register. |
| 6.1 Risk methodology | BR-2: extend likelihood × impact with `racial_residual = max(racial, territorial, technical) × 5`. |
| 8.2 DPIA | BR-2: every DPIA touching racial origin or PCT data must use the racialized template. |
| 8.5 Breach response | BR-1 + BR-3: notify APIB/CONAQ + Conselho Comunitário in addition to ANPD when affected data includes PCT data; OSINT bypass is itself a breach. |
| 8.7 Cross-border | BR-3: cross-border transfer of PCT data requires CPLI in addition to TIA. |
| A.7.2.5 DPIA | BR-2 supersedes for racialized scenarios. |
| A.7.5.x Disclosure | BR-3 supersedes for PCT data — disclosure governed by collective consent, not individual. |
| A.8.2.6 Automated decision-making | BR-2: bias indicators (racial / territorial / generational) become mandatory metadata. |

## 4. Reference implementation

A reference implementation of the controls described in BR-1, BR-2 and BR-3 is
maintained by the **SGPI** project at <https://github.com/uwandera/SGPI>. The
SGPI exposes:

| Annex | SGPI artifact |
|-------|---------------|
| BR-1 | `FerramentaOSINT` + `LimitesOSINT` models; `POST /api/v1/osint/operacao/{id}/validar` |
| BR-2 | `DPIARacializada` model; `POST /api/v1/dpia/`; `compliance/pims/integrations/dpia_metrics_from_sgpi.py` |
| BR-3 | `ComunidadeTradicional`, `DadosSoberania` models; `POST /api/v1/soberania/dados/{id}/cpli`; `ConselhoComunitario` workflow |

This is **one** possible implementation — the toolkit annexes here are
implementation-neutral and apply equally to manual / paper-based processes.

## 5. Out of scope

These annexes do **not** address:
- Sectorial Brazilian rules (e.g. health — Lei do CONITEC; financial — BACEN
  resolutions). Use the relevant sectorial framework alongside the PIMS.
- Federal/state employment law privacy issues — use the toolkit's main HR
  controls.
- Tributary data — handled by Receita Federal regulations, not LGPD.

---

*ISO/IEC 27701:2025 PIMS Toolkit · Brazilian Annexes · v1.0*
