# BR-2 — Racialized Data Protection Impact Assessment (DPIA Racializada)

| Field | Detail |
|-------|--------|
| **Document ID** | PIMS-BR-ANNEX-BR2-001 |
| **Version** | 1.0 |
| **Date** | April 2026 |
| **Owner** | DPO + Comitê de Promoção da Igualdade Racial |
| **Classification** | Public |
| **Standard** | ISO/IEC 27701:2025 (A.7.2.5) + LGPD Art. 38 + Estatuto da Igualdade Racial (Lei 12.288/2010) + Convenção Interamericana contra o Racismo, a Discriminação Racial e Formas Correlatas de Intolerância (promulgada pelo Decreto 10.932/2022) + ECA Digital (Lei 14.811/2024) + ILO Convention 169 |

---

## 1. Background

LGPD Article 38 requires a **Relatório de Impacto à Proteção de Dados Pessoais
(RIPD)** — equivalent to the GDPR DPIA — when processing creates risks to
fundamental rights. Brazilian doctrine and ANPD's normative production
(notably the ANPD's *Guia Orientativo de RIPD*, 2023) recognise that
fundamental rights include the right to **equality without racial
discrimination** (Constituição Federal Art. 5º + Estatuto da Igualdade Racial).

The standard DPIA template addresses *technical* and *legal* risk to PII
subjects. It does **not** systematically address **disparate impact** on
racially or ethnically vulnerabilized populations — even though the empirical
record of algorithmic systems in Brazil shows persistent racial disparities
(facial recognition false-positive rates against Black persons; predictive
policing reinforcing geographic concentration on periferias; credit scoring
echoing exclusion).

The **Racialized DPIA (DPIA Racializada)** extends the standard DPIA template
with three **mandatory** dimensions of analysis:

1. **Racial dimension** — disparate impact on Black, Indigenous, quilombola
   and PCT populations.
2. **Territorial dimension** — disparate impact on populations of *periferias*,
   favelas, terras indígenas, territórios quilombolas and other historically
   marginalised territories.
3. **Generational dimension** — disparate impact on children/adolescents
   (covered by ECA Digital) and on idosos (covered by Estatuto do Idoso).

This annex defines the additional template fields, the trigger criteria, and
the mandatory mitigation measures.

---

## 2. When is a Racialized DPIA mandatory?

A Racialized DPIA is **mandatory** (replacing the standard DPIA) when the
processing meets **any** of the conditions below — in addition to the standard
DPIA triggers from §7 of `07-CLAUSE8-OPERATION/PRIVACY-BY-DESIGN-PROCEDURE.md`:

| # | Trigger | Examples |
|---|---------|----------|
| RT-1 | Processing of `raça/cor` (LGPD Art. 5º II + Art. 11) at scale | National census subsets, public-policy beneficiary registries with race field |
| RT-2 | Decisions producing disparate effects on Black / Indigenous / quilombola populations | Triagem de fila SUS, scoring de auxílio social, decisões de matrícula escolar |
| RT-3 | OSINT or surveillance operations on territories | Periferias, terras indígenas, quilombolas — see also BR-1 |
| RT-4 | Processing of dados de menores under ECA Digital | Schools, social services, juvenile justice |
| RT-5 | AI/ML systems making or supporting decisions affecting access to public services | Triage chatbots, classification models, ranking systems |
| RT-6 | Processing of data of *povos e comunidades tradicionais* (PCT) | Indigenous, quilombola, ribeirinho, terreiro, ciganos — see also BR-3 |
| RT-7 | Cross-matching datasets where one of them is structured by race / origin | Cruzamento Censo × auxílio; Censo × cadastro escolar |

If **none** of RT-1 to RT-7 apply but the standard DPIA triggers do, perform
the standard DPIA (no racialized extension required).

---

## 3. Required template fields (in addition to standard DPIA)

A standard DPIA captures purpose, lawful basis, necessity, technical risk and
mitigation. The Racialized DPIA adds:

### 3.1 Racial dimension

| Field | Description |
|-------|-------------|
| `risco_discriminacao_racial` | Categorical level: baixo / médio / alto / crítico |
| `impacto_juventudes_negras` | Free text — describe the specific disparate effect on Black youth, with quantitative evidence where available |
| `impacto_povos_indigenas` | Free text — disparate effect on Indigenous peoples |
| `impacto_comunidades_quilombolas` | Free text — disparate effect on quilombola communities |
| `indicadores_vies_racial` | List of measurable bias indicators (e.g. *Disparate Impact Ratio*, *Equal Opportunity Difference*, *Statistical Parity Difference*) and observed values |

### 3.2 Territorial dimension

| Field | Description |
|-------|-------------|
| `risco_territorial` | Categorical level: baixo / médio / alto / crítico |
| `indicadores_vies_territorial` | Disparities by census tract / IBGE setor censitário / favela register / território conflagrado |
| `territorios_afetados` | Specific territories where disparate impact has been detected or is anticipated |

### 3.3 Generational dimension

| Field | Description |
|-------|-------------|
| `risco_geracional` | Categorical level: baixo / médio / alto / crítico |
| `indicadores_vies_geracional` | Disparities by age band; specific markers for children/adolescents (ECA Digital triggers) |
| `eca_digital_aplicavel` | Boolean — does ECA Digital apply (any data subject under 18)? |

### 3.4 Mitigation and approval

| Field | Description |
|-------|-------------|
| `medidas_mitigacao` | **Mandatory** — Free text describing concrete technical and organisational measures (e.g. resampling, reweighting, post-processing, k-anonymity ≥ 5 in small territories, mandatory human review, opt-in instead of opt-out for sensitive categories) |
| `responsavel_mitigacao_id` | Person responsible for executing mitigations |
| `data_mitigacao` | Target date |
| `aprovado_para_continuidade` | Boolean — set to `true` only after Conselho Comunitário review when populations RT-3 / RT-6 are involved |
| `data_aprovacao` | Date of formal approval |
| `revisor_id` | Reviewer (must be different from the operator and from the mitigation owner) |
| `motivo_rejeicao` | If rejected, the documented reason and the alternative recommended (which may be: do not process, or process with stronger mitigation) |

---

## 4. Methodology — racialized risk scoring

The standard DPIA scoring is *likelihood × impact* on a 1–5 × 1–5 grid (1–25
residual). The Racialized DPIA adds a **racialized residual** computed as:

```
residual_padrao   = likelihood × impact_tecnico
residual_racial   = max(racial, territorial, geracional, tecnico) × 5
residual_final    = max(residual_padrao, residual_racial)  -> capped at 25
```

The rationale: **a DPIA is not "low risk" if its residual harm to
vulnerabilized populations is high**, even if the technical residual is low.
Disparate impact cannot be "averaged away" against the population mean.

A reference implementation of this methodology lives in
`compliance/pims/integrations/dpia_metrics_from_sgpi.py` of the SGPI project.

---

## 5. Mandatory mitigation patterns

When `risco_discriminacao_racial`, `risco_territorial` or `risco_geracional`
reaches **alto** or **crítico**, the following mitigations are **mandatory**
(not optional) before approval:

| # | Pattern | Application |
|---|---------|-------------|
| MIT-1 | Qualified human review | LGPD Art. 20 — automated decision must be reviewable by a human qualified in the relevant population's lived experience |
| MIT-2 | Statistical parity targets | Disparate Impact Ratio ≥ 0.8 between vulnerabilized and reference populations, measured per release |
| MIT-3 | Spatial generalisation (k-anonymity) | k ≥ 5 within municipalities < 20k population; k ≥ 3 elsewhere |
| MIT-4 | Opt-in for sensitive attributes | Race, ethnicity, religion, sexual orientation cannot be inferred without explicit purpose-bound consent |
| MIT-5 | Council oversight | Conselho Comunitário (with representation from the affected populations) must review and approve operations on PCT data |
| MIT-6 | Documented model lineage | Training-data provenance documented; no use of internet-scraped data without licence |
| MIT-7 | Continuous monitoring | KPIs on disparate impact published quarterly; degradation triggers retraining or suspension |

---

## 6. Mapping to ISO/IEC 27701:2025

| ISO 27701:2025 | BR-2 extension |
|----------------|---------------|
| A.7.2.5 — DPIA | Racialized DPIA replaces standard DPIA when §2 triggers apply |
| A.8.2.6 — Automated decision-making and profiling | MIT-1, MIT-2 |
| A.7.4.1 — De-identification and anonymisation | MIT-3 |
| §6.1 — Risk methodology | §4 racialized residual |
| §9.1 — Monitoring | MIT-7 |

---

## 7. Reference: SGPI implementation

```
backend/app/models/dpia_racializada.py     # DPIARacializada model
backend/app/routers/dpia_racializada.py    # POST /api/v1/dpia/, GET /api/v1/dpia/{id}/aprovar, ...
backend/app/services/dpia_service.py       # DPIA workflow
```

The SGPI's `DPIARacializada` model maps 1:1 to the fields in §3.

---

*ISO/IEC 27701:2025 PIMS Toolkit · Annex BR-2 · v1.0*
