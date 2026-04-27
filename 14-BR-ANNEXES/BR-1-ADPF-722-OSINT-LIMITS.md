# BR-1 — ADPF 722/STF and OSINT Limits

| Field | Detail |
|-------|--------|
| **Document ID** | PIMS-BR-ANNEX-BR1-001 |
| **Version** | 1.0 |
| **Date** | April 2026 |
| **Owner** | DPO + Encarregado de Segurança da Informação (CISO) |
| **Classification** | Public |
| **Standard** | ISO/IEC 27701:2025 (A.7.2.1, A.7.3.1, A.7.5.1, A.8.2.6) + LGPD Art. 6º, 7º, 11 + ADPF 722/STF + Constituição Federal Art. 5º IV/IX/X/XVI/XVII + Lei de Acesso à Informação (12.527/2011) |

---

## 1. Background

In **April 2024**, the Supremo Tribunal Federal (STF) ruled on **Arguição de
Descumprimento de Preceito Fundamental (ADPF) 722** that the Brazilian State
may **not** conduct systematic intelligence collection or surveillance of
citizens for **political, ideological, religious, racial, ethnic, or trade
union reasons**. The ADPF originated in the so-called *"dossiê antifascista"*
case where the federal Ministry of Justice was found to have compiled
ideological profiles of public servants and academics.

ADPF 722 is the **constitutional ceiling** on what an intelligence /
investigative organ — including any organisation conducting OSINT (open-source
intelligence) — may do. It applies **regardless** of whether the data is
"public": collecting, aggregating, storing, profiling and inferring from
otherwise-public posts on social media is restricted when the *purpose* falls
within the prohibited categories.

This annex is **non-negotiable** for any Brazilian public-sector body. Private
organisations performing OSINT (compliance, fraud, due-diligence, journalism,
research) should treat ADPF 722 as good practice and recall that LGPD Art. 7º
III–VI and Art. 11 still apply to public data once it is collected.

---

## 2. Scope

This annex applies to:

- Open-source intelligence (OSINT) operations targeting natural persons.
- Aggregation of public administrative data (transparency portals, court
  filings, gazettes) into profiles of identifiable persons.
- Web scraping of social media, blogs, news sources for individual profiling.
- Any algorithm or pipeline that *infers* political/ideological/religious/
  racial/ethnic/union affiliation from open data.

This annex does **not** replace LGPD: lawful basis under LGPD remains
necessary, and ADPF 722 is **subtractive** — it carves out categories of
processing that are unlawful even if a lawful basis would otherwise exist.

---

## 3. Prohibited purposes (constitutional ceiling)

The following purposes are **prohibited** by ADPF 722 and any operation falling
within them must be refused, escalated to the DPO, and logged:

| # | Prohibited purpose | Examples |
|---|--------------------|----------|
| P1 | Political profiling | Mapping voting intent, party affiliation, attendance at rallies |
| P2 | Ideological profiling | Classifying persons as "antifascist", "socialist", "right-wing", etc. |
| P3 | Religious profiling | Mapping religious affiliation, frequenting of *terreiros*, etc. |
| P4 | Racial / ethnic profiling | Profiles structured by race / colour / ethnicity for surveillance |
| P5 | Trade union profiling | Mapping union membership or activism |
| P6 | Journalistic source profiling | Identifying journalistic sources from open data |
| P7 | Activist / human rights defender profiling | When the purpose is *intimidation* or *suppression* |

Note that the **same data** (e.g. a Twitter profile) can be lawfully processed
for unrelated purposes (e.g. fraud investigation) — what is prohibited is the
*purpose*, not the data.

---

## 4. Permitted purposes (with safeguards)

OSINT may be conducted, with documented safeguards, for purposes such as:

- Investigation of specific crimes (with judicial authorisation when required).
- Fraud detection and prevention.
- Due diligence (KYC/AML, supplier integrity).
- Crisis response (missing persons, disaster management).
- Cybersecurity threat intelligence (focusing on infrastructure, not on
  individuals' political views).
- Journalism and academic research (with the heightened protections of
  journalistic / academic privilege).

Even when the purpose is permitted, the operation must comply with ADPF 722's
**proportionality test** (necessity, proportionality, minimum intrusion).

---

## 5. Required controls (PIMS extensions)

### 5.1 Pre-operation controls — **must execute before any data collection**

| Control | Requirement |
|---------|-------------|
| **BR-1.1** | Document the operation's *specific* purpose, target categories, expected dataset, retention period, lawful basis (LGPD Art. 7º or 11) and operational lead. |
| **BR-1.2** | Validate the operation against the prohibited-purpose list (§3) — operation must be **refused** if any P1–P7 trigger is matched. Validation must be performed by a person other than the requester (segregation of duties). |
| **BR-1.3** | Conduct a **Racialized DPIA (BR-2)** when the operation concerns vulnerabilized populations (juventudes negras periféricas, povos indígenas, quilombolas, comunidades tradicionais, PCT) — even when the targets are not these populations directly, but the *outputs* may produce disparate impact. |
| **BR-1.4** | Document **technical limits** (`LimitesOSINT`): max records collected, max retention period, fields excluded by default (race, religion, political opinion, union, sexual orientation), automated stop conditions (e.g. operation freezes if it begins inferring P3 / P4 / P5 attributes). |
| **BR-1.5** | Obtain authorisation from a designated authority — minimum DPO + operational lead; for sensitive operations also Comissão de Ética / Conselho Comunitário. |

### 5.2 Run-time controls — **must execute during data collection**

| Control | Requirement |
|---------|-------------|
| **BR-1.6** | Collect only data within the documented technical limits (§5.1 BR-1.4). |
| **BR-1.7** | Block, by automated rule, the inference of any P1–P7 attribute. If a model/heuristic begins to produce such inferences, suspend the operation and notify DPO + operational lead. |
| **BR-1.8** | Log every collection action (URL, timestamp, operator, justification) to an immutable audit trail. |
| **BR-1.9** | Encrypt collected data at rest and in transit; minimise the on-disk window before processing/disposal. |

### 5.3 Post-operation controls — **must execute after data collection**

| Control | Requirement |
|---------|-------------|
| **BR-1.10** | Review the produced dataset for incidentally collected sensitive attributes (LGPD Art. 11) and either justify with adequate basis or delete with audit log. |
| **BR-1.11** | Apply documented retention period — automatic deletion when retention expires; document any extension. |
| **BR-1.12** | Provide subjects with transparency, where this would not compromise the legitimate purpose (LGPD Art. 9º + Art. 18). |
| **BR-1.13** | Report aggregate statistics (operation count, data subjects affected, sensitive-attribute findings, refusals due to ADPF 722 triggers) to the Conselho Comunitário / oversight body on a quarterly basis. |

---

## 6. Bypass = breach

If an operation is started **without** the BR-1 validation step (§5.1 BR-1.2)
or with a falsified justification, this **is itself a privacy breach** under
LGPD Art. 48 + Res. ANPD 15/2024 — even if no PII has yet been disclosed
externally — because the constitutional ceiling has been crossed.

In such cases:

1. Suspend the operation immediately (technical containment).
2. Trigger the breach response procedure
   ([`07-CLAUSE8-OPERATION/PRIVACY-BREACH-RESPONSE-PROCEDURE.md`](../07-CLAUSE8-OPERATION/PRIVACY-BREACH-RESPONSE-PROCEDURE.md))
   plus the Brazilian addendum
   ([`14-BR-ANNEXES/BR-INCIDENT-RESPONSE-ANPD.md`](BR-INCIDENT-RESPONSE-ANPD.md)).
3. Notify ANPD within 72 h.
4. Notify the supervisory body (e.g. Ministério Público, in the case of public
   bodies; Conselho Comunitário in the case of operations on PCT data).

---

## 7. Mapping to ISO/IEC 27701:2025 controls

| ISO 27701:2025 control | BR-1 application |
|-----------------------|-----------------|
| A.7.2.1 Identify and document purposes | BR-1.1 — explicit operation purpose required |
| A.7.2.2 Lawful basis | BR-1.1 + LGPD Art. 7º/11 base |
| A.7.2.5 DPIA | BR-1.3 — racialized DPIA when vulnerabilized populations involved |
| A.7.3.1 Limit collection | BR-1.4 + BR-1.6 — technical limits |
| A.7.5.1 Basis for transfer | BR-1.13 — disclosure to oversight bodies |
| A.8.2.6 Automated decision-making | BR-1.7 — block prohibited inferences |
| §8.5 Breach response | §6 — bypass is breach |

---

## 8. Reference: SGPI implementation

The SGPI project implements BR-1 with:

```
backend/app/models/ferramenta_osint.py    # FerramentaOSINT
backend/app/models/limites_osint.py        # LimitesOSINT — fields, retention, stop rules
backend/app/routers/ferramentas_osint.py   # POST /api/v1/osint/operacao
backend/app/routers/limites_osint.py       # POST /api/v1/osint/operacao/{id}/validar
                                            # — implements BR-1.2 + BR-1.7 in code
```

The validation endpoint refuses the operation if any P1–P7 trigger matches and
records the refusal to the immutable audit log.

---

*ISO/IEC 27701:2025 PIMS Toolkit · Annex BR-1 · v1.0*
