# BR — Privacy Breach Response — Brazilian Addendum (LGPD / ANPD)

| Field | Detail |
|-------|--------|
| **Document ID** | PIMS-BR-ANNEX-BR-IR-001 |
| **Version** | 1.0 |
| **Date** | April 2026 |
| **Owner** | DPO (Encarregado) + SecOps |
| **Classification** | Internal — operational runbook |
| **Standard** | ISO/IEC 27701:2025 §8.5 + ISO/IEC 27001:2022 A.16 + ISO/IEC 42001:2023 §10 + LGPD Art. 48 + Resolução ANPD nº 15/2024 (incident notification) + ECA Digital + ILO Convention 169 Art. 6 |

---

## 1. Purpose

This addendum localises the toolkit's generic
[`07-CLAUSE8-OPERATION/PRIVACY-BREACH-RESPONSE-PROCEDURE.md`](../07-CLAUSE8-OPERATION/PRIVACY-BREACH-RESPONSE-PROCEDURE.md)
to Brazilian regulatory and ethical requirements:

- **LGPD Art. 48** + **Resolução ANPD nº 15/2024** — notification timeline,
  content and channels.
- **ADPF 722 / Annex BR-1** — OSINT bypass is itself a breach, even before
  data is exposed.
- **ECA Digital** — special handling when data of children/adolescents is
  involved.
- **ILO 169 + Annex BR-3** — additional notification track for breaches
  affecting *povos e comunidades tradicionais (PCT)*.

It is published as a **runbook** — concrete steps, time windows, ownership
and SLAs — derived from the operational documentation of the SGPI reference
implementation
(<https://github.com/uwandera/SGPI/blob/main/content/docs-html/incident-response.html>),
republished here under the same MIT licence as the rest of the toolkit.

---

## 2. The 7-phase runbook

| # | Phase | Target window |
|---|-------|---------------|
| 1 | Detection and triage | 0–2 h after initial signal |
| 2 | Immediate containment | 0–4 h (S1) · 0–8 h (S2/S3) |
| 3 | Impact assessment | 4–24 h after containment |
| 4 | Notification | ANPD: ≤ 72 h · Subjects: reasonable time · Communities: immediate |
| 5 | Eradication and correction | 24–72 h after containment |
| 6 | Recovery and reactivation | After eradication · ≤ 7 days for S1 |
| 7 | Post-incident and improvement | Up to 30 days after closure |

---

## 3. Phase 1 — Detection and triage (0–2 h)

**Legal basis / references:** LGPD Art. 48 · ISO 27701 §8.2 · immutable AuditLog

### Detection signals
- AuditLog DELETE/UPDATE blocked alert — possible tampering of consent or DPIA records.
- HMAC chain verification failure on consent ledger — tampering of immutable records (LGPD Art. 8).
- JWT anomaly: elevated role claim without recorded MFA — possible privilege escalation.
- High-volume access to vulnerable-territory or community endpoints outside operational hours — territorial enumeration.
- OSINT operation created **without** prior call to the ADPF 722 validator — possible BR-1 bypass.

### Triage actions
1. **Classify the incident** — does it involve PII? PCT data (BR-3)? Children/adolescents (ECA Digital)? *(Owner: DPO)*
2. **Open the incident protocol** with an immutable timestamp in the AuditLog — never on the affected system. *(Owner: SecOps + DPO)*
3. **Apply severity matrix** — determines whether the 72 h ANPD clock starts now. *(Owner: DPO)*

### Severity matrix

| Severity | Trigger | ANPD clock |
|----------|---------|-----------|
| **S1 critical** | Racialized data or PCT data affected | **Starts now** |
| **S1 critical** | Child/adolescent data affected (ECA Digital) | **Starts now** |
| **S2 high** | Sensitive PII (LGPD Art. 11) | Evaluate within 4 h |
| **S3 medium** | Non-sensitive PII | Risk-assessed before starting clock |

---

## 4. Phase 2 — Immediate containment (0–4 h S1 · 0–8 h S2/S3)

**Legal basis / references:** LGPD Art. 46 · ISO 27701 §8.4 · ADPF 722

1. If OSINT or AI module involved: suspend via the application API (e.g. `PATCH /osint/operacao/{id}/suspender`, set `ModuloIA.status='PAUSED'`) — **never by direct DB writes**.
2. Revoke compromised JWTs in the IdP; invalidate suspect sessions; **rotate the RS256 signing key** if compromised.
3. If PCT data affected: notify the community representation **and** APIB/CONAQ/FUNAI/Fundação Palmares **immediately**, regardless of the ANPD clock.
4. Preserve evidence: snapshot AuditLog, gateway logs, export consent ledger with hashes to immutable storage (WORM).
5. Activate gateway circuit-breaker for affected endpoints. **Do not** take down the entire system — preserve the data subject portal (LGPD Art. 18).

---

## 5. Phase 3 — Impact assessment (4–24 h)

**Legal basis / references:** LGPD Art. 48 §1 · DPIA Racializada (Annex BR-2) · ISO 42001 §8.5

Mandatory questions:
1. Were racialized fields exposed (`impacto_juventudes_negras`, `impacto_povos_indigenas`, `indicadores_vies_racial`)? — **Automatic** ANPD notification trigger.
2. Was the consent ledger HMAC chain broken? Which records / blocks?
3. Were any algorithmic decisions taken with compromised data? Check `revisao_humana_qualificada=false` records in the affected period.
4. Was child/adolescent data affected? — Special notification regime for legal guardians.
5. Did the incident occur in a *território conflagrado*? — Amplifies risk-to-life of subjects; notify competent authorities.

---

## 6. Phase 4 — Notification

**Legal basis / references:** LGPD Art. 48 · LGPD Art. 18 · ILO 169 · Res. ANPD 15/2024

| Recipient | SLA | Channel |
|-----------|-----|---------|
| ANPD | **≤ 72 h** after clock starts | ANPD official portal + registered e-mail |
| Subjects | Reasonable time (LGPD) | E-mail + subject portal |
| Conselho Comunitário | **Immediate** if community data affected | Meeting + official messaging |
| APIB / CONAQ / FUNAI / Fundação Palmares | Immediate (ILO 169) | Phone + ofício |
| Legal guardian (minor) | Immediate (ECA Digital) | E-mail + phone |
| MPF / MPU | When ADPF 722 violation suspected | Ofício |

### Minimum content of ANPD notification
- Nature of affected data — explicit flag if racialized, indigenous, quilombola, or minor's data.
- Number of subjects affected (with methodology if estimated).
- Technical and organisational containment measures, with reference to suspended endpoints.
- Result of emergency racialized DPIA — include AuditLog hash of the record.
- DPO identification and direct contact.

---

## 7. Phase 5 — Eradication and correction (24–72 h)

**Legal basis / references:** LGPD Art. 46 · ISO 27001 A.16 · ISO 42001 §9

1. Rotate **all** keys: application secret, encryption key, HMAC signing key, IdP RS256 keypair. Generate with cryptographically secure RNG.
2. Re-verify the consent ledger HMAC chain after rotation — confirm integrity with the new key.
3. If an AI module was affected: full bias re-audit before reactivation. **Disparate Impact Ratio must be > 0.8.**
4. Implement any state-machine enforcement gaps that were exploited (server-side, not by convention).
5. For PCT data: do **not** assume previous CPLI is still valid — require fresh CPLI per Annex BR-3 §4.

---

## 8. Phase 6 — Recovery and reactivation (≤ 7 days for S1)

**Legal basis / references:** LGPD Art. 18 · ISO 27701 §8.5 · ILO 169 Art. 6

| Component | Recovery SLA |
|-----------|--------------|
| Data subject portal (LGPD Art. 18) | **< 24 h always** — access/correction/deletion rights are inalienable |
| OSINT / AI | < 7 days, with revalidation |
| General data | < 15 days |
| Sovereignty (CPLI) | **No minimum SLA** — wait for fresh CPLI |

Actions:
1. AI modules: reactivate only after qualified human review approval **and** fresh racialized DPIA. State `PAUSED → ACTIVE` requires a reviewer different from the operator.
2. OSINT: reactivate only after fresh ADPF 722 validation with clean result. Document the validating authority in the AuditLog.
3. Data subject portal: restore **first** — subject rights are not paused during incidents.
4. Sovereignty data: process only after **fresh CPLI** is recorded — even if the previous CPLI was technically active. ILO 169 precautionary principle.
5. Communicate reactivation to the affected `ConselhoComunitario` *before* resuming territorial data collection.

---

## 9. Phase 7 — Post-incident and improvement (≤ 30 days)

**Legal basis / references:** LGPD Art. 48 §3 · ISO 27001 A.16.1.6 · ISO 42001 §10

1. Implement server-side state-machine enforcement for any gap that was exploited — **before** the next sprint.
2. Review gateway rate limits: per-organisation limits in addition to per-user, especially for territorial and consent endpoints.
3. Schedule dedicated penetration testing on the highest-risk components (typically Sovereignty endpoints) before the next release.
4. Update this runbook with lessons learned — version-tag in the repository (`incident/<protocol-id>`).
5. Report corrective actions to the Conselho Comunitário and to the ANPD (LGPD Art. 48 §3).

---

## 10. Where this fits in the toolkit

| Layer | Document |
|-------|----------|
| Generic policy | `02-PIMS-POLICY/PRIVACY-POLICY.md` |
| Generic procedure (multi-jurisdiction) | `07-CLAUSE8-OPERATION/PRIVACY-BREACH-RESPONSE-PROCEDURE.md` (note: that file currently contains the gap-assessment checklist by mistake — see issue tracker; this addendum stands on its own meanwhile) |
| **Brazilian runbook (this document)** | `14-BR-ANNEXES/BR-INCIDENT-RESPONSE-ANPD.md` |
| Privacy by Design | `07-CLAUSE8-OPERATION/PRIVACY-BY-DESIGN-PROCEDURE.md` |
| OSINT bypass = breach | `14-BR-ANNEXES/BR-1-ADPF-722-OSINT-LIMITS.md` §6 |
| PCT-specific notification | `14-BR-ANNEXES/BR-3-DIGITAL-SOVEREIGNTY-CPLI.md` §4.5 |

---

*ISO/IEC 27701:2025 PIMS Toolkit · Brazilian Addendum to Breach Response · v1.0*
