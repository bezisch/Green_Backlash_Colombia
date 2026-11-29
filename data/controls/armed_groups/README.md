# Municipal panel of illegal armed group presence and violence, Colombia 2018–2026

File: `panel_violencia_grupos_armados_2018_2026.xlsx` (sheet `Panel`)

## Overview

| Feature | Value |
|---|---|
| Unit of observation | Municipality-year |
| Time coverage | 2018–2026 (2026 is incomplete; see *Data cutoffs*) |
| Geographic coverage | 1,122 municipalities and non-municipalized areas of Colombia |
| Rows | 10,098 (1,122 municipalities × 9 years), balanced panel |
| Identifier | `cod_dane` + `anio` |
| Variables | 26 |

The table combines two sources that measure different things:

1. **Early warnings from the Ombudsman's Office (Defensoría del Pueblo)** (variables starting with `at_`). They measure **reported risk** from the presence of armed groups.
2. **Cases from the CNMH Observatory of Memory and Conflict (OMC)** (variables starting with `ab_`, `as_`, `mas_`, `sec_`, `rec_`, `omc_`). They measure **documented violent events**.

**What a 0 means.** A value of 0 means no warnings or cases were recorded for that municipality and year. It does not mean the absence of the group or of violence was verified.

---

## Official data sources

| Source | Agency | Input | Cutoff / version | Access |
|---|---|---|---|---|
| Early Warning System (Sistema de Alertas Tempranas, SAT) | Defensoría del Pueblo (Colombian Ombudsman's Office), Delegate Office for Risk Prevention and the Early Warning System | "Reporte de consulta de Alertas Tempranas": 359 warnings issued between 2018-01-02 and 2026-11-27 | Report generated 2026-11-29 | https://www.defensoria.gov.co |
| Observatory of Memory and Conflict (Observatorio de Memoria y Conflicto, OMC) | National Center for Historical Memory (Centro Nacional de Memoria Histórica, CNMH) | **Case** databases for: Armed Actions (Acciones Bélicas), Selective Killings (Asesinatos Selectivos), Massacres (Masacres), Kidnappings (Secuestros) and Forced Recruitment (Reclutamiento Forzado) | **Cutoff: September 30, 2026** (version 202609) | https://micrositios.centrodememoriahistorica.gov.co/observatorio/ |
| National Geostatistical Framework (Marco Geoestadístico Nacional, MGN) 2018 | National Administrative Department of Statistics (DANE) | Municipal list and DIVIPOLA codes | 2018 | https://geoportal.dane.gov.co (copy used: github.com/caticoa3/colombia_mapa) |

**Methodological reference (not a data source):** Fundación Paz & Reconciliación (Pares), *Balance de grupos armados 2025* (December 2025). Three elements were taken from this report: binary counting by municipality-year, grouping armed groups into comparable lines, and the dispute criterion.

---

## Variable dictionary

### Identifiers

| Variable | Type | Description |
|---|---|---|
| `cod_dane` | Text (5 digits) | DIVIPOLA municipality code (DANE, MGN 2018). Stored as text to keep the leading zero (e.g., `05001`). |
| `municipio` | Text | Municipality name. |
| `departamento` | Text | Department (first-level administrative unit) name. |
| `anio` | Integer | Calendar year (2018–2026). |

### Block 1 – Early warnings, Ombudsman's Office (`at_`)

The presence dummies have a **1-year validity window**: they equal 1 if a warning issued in year *t* or year *t−1* mentions the group in the municipality. The reason is that a warning is not reissued every year even when the risk continues.

| Variable | Type | Description |
|---|---|---|
| `at_n_alertas` | Count | Number of early warnings issued in the year that include the municipality (no validity window). |
| `at_presencia_ELN` | Dummy 0/1 | Presence of the National Liberation Army (ELN). |
| `at_presencia_AGC_EGC` | Dummy 0/1 | Presence of the Clan del Golfo, which calls itself Autodefensas Gaitanistas de Colombia (AGC) and later Ejército Gaitanista de Colombia (EGC). |
| `at_presencia_DISIDENCIAS` | Dummy 0/1 | Presence of FARC-EP dissident groups: all factions grouped together, including Comandos de la Frontera and Guerrillas Unidas del Pacífico. |
| `at_presencia_EPL` | Dummy 0/1 | Presence of the EPL (Popular Liberation Army) / "Los Pelusos". |
| `at_presencia_GAO` | Dummy 0/1 | Presence of at least one organized armed group (GAO) line: ELN, AGC/EGC, dissidents, EPL, or other GAOs (Autodefensas Conquistadoras de la Sierra Nevada and Caparros). Organized crime gangs are not included. |
| `at_n_lineas_GAO` | Count (0–5) | Number of GAO lines present in the municipality-year. |
| `at_disputa` | Dummy 0/1 | Equals 1 if two or more GAO lines are present in the same municipality-year (Pares criterion). |

### Block 2 – Cases from the Observatory of Memory and Conflict, CNMH

All variables in this block count **only cases attributed to illegal armed groups**, that is, cases whose alleged perpetrator (*presunto responsable*) is:

- `GUERRILLA` (guerrilla)
- `GRUPO POSDESMOVILIZACIÓN` (post-demobilization group)
- `GRUPO ARMADO NO IDENTIFICADO` (unidentified armed group), which includes "presencia GAO sin atribución" (GAO presence without attribution)
- combinations of these with other actors

Cases attributed **only** to state agents, to `DESCONOCIDO` (unknown) or to `OTRO` (other) are excluded. Cases are assigned to the year and municipality where the event occurred.

| Variable | Type | Source database | Description |
|---|---|---|---|
| `ab_casos_gao` | Count | Armed Actions | Armed actions (combat, harassment, ambushes, attacks on installations, etc.) in which an illegal armed group appears in any of the *Grupo Armado 1, 2 or 3* fields. |
| `ab_ofensivas_gao` | Count | Armed Actions | Subset of `ab_casos_gao`: actions whose *Iniciativa* (initiative) belongs to an organized armed group. Measures offensive activity by the groups. |
| `as_casos_gao` | Count | Selective Killings | Selective killing cases committed by illegal armed groups. |
| `as_victimas_gao` | Count | Selective Killings | Number of victims in those cases. |
| `mas_casos_gao` | Count | Massacres | Massacre cases committed by illegal armed groups. |
| `mas_victimas_gao` | Count | Massacres | Number of victims in those massacres. |
| `sec_casos_gao` | Count | Kidnappings | Kidnapping cases committed by illegal armed groups. |
| `rec_casos_gao` | Count | Forced Recruitment | Cases of recruitment and use of children and adolescents by illegal armed groups. Heavily underreported. |
| `omc_ELN` | Count | All 5 databases | Cases specifically attributed to the ELN. |
| `omc_DIS` | Count | All 5 databases | Cases attributed to FARC dissident groups. |
| `omc_AGC` | Count | All 5 databases | Cases attributed to the Clan del Golfo / AGC / Urabeños / Águilas Negras (a single CNMH category). |
| `omc_EPL` | Count | All 5 databases | Cases attributed to the EPL dissident group. |

### Block 3 – Violence index (formula columns in Excel)

| Variable | Type | Description |
|---|---|---|
| `indice_violencia_gao` | Count | `ab_casos_gao + as_casos_gao + mas_casos_gao + sec_casos_gao`. Recruitment is left out because of underreporting. |
| `violencia_gao` | Dummy 0/1 | Equals 1 if `indice_violencia_gao > 0`. |

---

## Data cutoffs

- **Early warnings:** through 2026-11-27 (report of 2026-11-29).
- **OMC-CNMH case databases:** **cutoff September 30, 2026.** As a result, **2026 is an incomplete year** and is not directly comparable to earlier years. The OMC also documents cases with a lag, so the most recent months and years tend to be underreported.

## Processing and decisions

1. **Municipality matching.**
   - The early warnings list municipalities as text (e.g., "Convención, El Carmen, Teorama (Norte de Santander)"). They were split and matched to DIVIPOLA codes by municipality and department name. All 1,089 municipality-warning mentions were matched.
   - The OMC databases include the DANE code directly.
2. **OMC cases dropped (65 cases from 2018–2026 in total):**
   - records with a department code but no municipality (`xx000`);
   - events that occurred abroad (`EXVEN`, `EXECU`);
   - records with no municipality (`00000`);
   - events in Belén de Bajirá (`27086`), a municipality created after the 2018 MGN.
3. **Grouping into lines, following Pares.**
   - All FARC dissident factions are grouped into a single line, because they change names and structure frequently.
   - Groups that the Ombudsman's Office names separately (Rastrojos, Paisas, local gangs, transnational actors) are treated as organized crime and do not count as GAOs.
4. **Incomplete attribution by group.** A large share of selective killings and massacres is recorded as "presencia GAO sin atribución" (GAO presence without attribution). The `omc_*` variables therefore underestimate each group's activity. Use them to compare across groups, not as total measures.
5. **Groups assigned per warning, not per municipality.** The Ombudsman's Office lists the groups for the warning as a whole. If a warning covers several municipalities, every municipality is assigned every group mentioned. This can inflate `at_disputa` for warnings that cover several municipalities.

## Recommendations for use in regressions

- As a control for armed violence, prefer `indice_violencia_gao` (as `log(1+x)` or as a rate per 10,000 inhabitants) or `violencia_gao`. Use `at_presencia_GAO` or `at_disputa` as a control for presence and risk.
- Measure controls **before treatment**, or use lags, to avoid controlling for variables the treatment itself may have changed.
- The table does not include population. To compute rates, use DANE's municipal population projections.
- Early warnings and cases measure different phenomena (reported risk versus documented events). Combining them into a single indicator is not recommended.

## Suggested citations

- Defensoría del Pueblo (2026). *Reporte de consulta de Alertas Tempranas*. Sistema de Alertas Tempranas. Accessed November 29, 2026.
- Centro Nacional de Memoria Histórica (2026). *Observatorio de Memoria y Conflicto: bases de datos de casos de acciones bélicas, asesinatos selectivos, masacres, secuestros y reclutamiento forzado*. Cutoff September 30, 2026.
- DANE (2018). *Marco Geoestadístico Nacional – Nivel municipio*.
- Fundación Paz & Reconciliación (2025). *Balance de grupos armados 2025*. Bogotá: Pares.
