# 🧱 WFRC BigQuery Naming & Labeling Standards

_Last updated: October 2025_  
_Contact: Analytics Team (WFRC)_

---

## Overview

This page documents the **WFRC conventions for organizing datasets and tables in BigQuery**.  
The goal is to keep our modeling data structured, searchable, and consistent across projects, systems, and consultants.

---

## 🧩 Dataset Naming Convention

Each dataset name follows this structure:
<prefix><project_or_model><source_or_content>_<year>

**Example:**

prd_tdm_hts_2023



| Element | Meaning | Example |
|----------|----------|----------|
| `prefix` | Stage of data in lifecycle | `src`, `ext`, `prd` |
| `project_or_model` | Model system or project name | `tdm`, `abm`, `lu` |
| `source_or_content` | Data source or content type | `hts`, `cv`, `taz` |
| `year` | Primary data year | `2023` |

---

## 🔖 Prefix Definitions

| Prefix | Meaning | Description | Owned by |
|---------|----------|--------------|-----------|
| `src_` | **Source** | Data ingested from external systems or raw sources (e.g., HTS survey, UDOT feeds, Locus exports). | WFRC / External system |
| `ext_` | **External** | Consultant-delivered or partner-processed datasets not yet WFRC-final. | Consultant / Partner |
| `prd_` | **Production** | WFRC-approved, final datasets ready for modeling or publication. | WFRC |
| `stg_` *(optional)* | **Staging** | Temporary or intermediate processing steps (optional use). | WFRC |

**Example data flow:**
src_hts_2023 → ext_rsg_hts_2023 → prd_tdm_hts_2023


---

## 🧠 Abbreviations

| Term | Abbreviation | Example |
|------|---------------|----------|
| Household Travel Survey | `hts` | `prd_tdm_hts_2023` |
| Travel Demand Model | `tdm` | `prd_tdm_taz_2021` |
| Activity-Based Model | `abm` | `prd_abm_lu_2025` |
| Land Use | `lu` | `prd_abm_lu_2025` |
| Personal Vehicle | `pv` | `ext_tdm_pv_2023` |
| Commercial Vehicle | `cv` | `ext_tdm_cv_2023` |
| Truck | `trk` | `ext_tdm_trk_2023` |
| Traffic Analysis Zone | `taz` | `prd_tdm_taz_2021` |

---

## 🏷️ Dataset Labeling Schema

Use BigQuery **labels** to make datasets searchable and traceable.  
Apply at the dataset level and update as datasets evolve.

### **Core Labels**

| Label Key | Description | Example Value |
|------------|--------------|----------------|
| `stage` | Lifecycle stage | `source`, `external`, `production` |
| `system` | Source or model system | `locus`, `tdm`, `hts` |
| `owner` | Responsible organization | `wfrc`, `rsg`, `udot` |
| `year` | Data year | `2023` |
| `verified` | WFRC verification status | `true`, `false` |

### **Optional Labels**

| Label Key | Description | Example Value |
|------------|--------------|----------------|
| `project_type` | Category of model | `hts`, `abm`, `taz`, `landuse` |
| `update_cycle` | Frequency of update | `annual`, `periodic`, `one_time` |
| `source_type` | How data was obtained | `survey`, `feed`, `consultant`, `download` |
| `sensitivity` | Data sensitivity | `public`, `restricted`, `confidential` |

---

## 🧱 Label Examples

**Example 1 — Source (Locus)**
```bash
bq update \
--set_label stage:source \
--set_label system:locus \
--set_label owner:wfrc \
--set_label year:2023 \
wfrc-modeling-data:src_locus_personal_vehicle_2023


---

## 🧠 Abbreviations

| Term | Abbreviation | Example |
|------|---------------|----------|
| Household Travel Survey | `hts` | `prd_tdm_hts_2023` |
| Travel Demand Model | `tdm` | `prd_tdm_taz_2021` |
| Activity-Based Model | `abm` | `prd_abm_lu_2025` |
| Land Use | `lu` | `prd_abm_lu_2025` |
| Personal Vehicle | `pv` | `ext_tdm_pv_2023` |
| Commercial Vehicle | `cv` | `ext_tdm_cv_2023` |
| Truck | `trk` | `ext_tdm_trk_2023` |
| Traffic Analysis Zone | `taz` | `prd_tdm_taz_2021` |

---

## 🏷️ Dataset Labeling Schema

Use BigQuery **labels** to make datasets searchable and traceable.  
Apply at the dataset level and update as datasets evolve.

### **Core Labels**

| Label Key | Description | Example Value |
|------------|--------------|----------------|
| `stage` | Lifecycle stage | `source`, `external`, `production` |
| `system` | Source or model system | `locus`, `tdm`, `hts` |
| `owner` | Responsible organization | `wfrc`, `rsg`, `udot` |
| `year` | Data year | `2023` |
| `verified` | WFRC verification status | `true`, `false` |

### **Optional Labels**

| Label Key | Description | Example Value |
|------------|--------------|----------------|
| `project_type` | Category of model | `hts`, `abm`, `taz`, `landuse` |
| `update_cycle` | Frequency of update | `annual`, `periodic`, `one_time` |
| `source_type` | How data was obtained | `survey`, `feed`, `consultant`, `download` |
| `sensitivity` | Data sensitivity | `public`, `restricted`, `confidential` |

---

## 🧱 Label Examples

**Example 1 — Source (Locus)**
```bash
bq update \
--set_label stage:source \
--set_label system:locus \
--set_label owner:wfrc \
--set_label year:2023 \
wfrc-modeling-data:src_locus_personal_vehicle_2023

**Example 2 — Consultant-delivered**
bq update \
--set_label stage:external \
--set_label owner:rsg \
--set_label system:hts \
--set_label verified:false \
wfrc-modeling-data:ext_rsg_hts_2023

**Example 3 — WFRC Production**
bq update \
--set_label stage:production \
--set_label owner:wfrc \
--set_label system:tdm \
--set_label verified:true \
wfrc-modeling-data:prd_tdm_hts_2023


wfrc-modeling-data
├── src_hts_2023
├── src_locus_commercial_vehicle_2023
├── ext_rsg_hts_2023
├── ext_tdm_cv_2023
├── prd_tdm_hts_2023
├── prd_tdm_taz_2021
├── prd_abm_lu_2025


✅ Best Practices

- Keep names lowercase and use underscores (_) as separators.
- Include year when datasets are versioned or time-specific.
- Never overwrite production (prd_) datasets — use new year/version.  ????
- Use labels instead of longer names for metadata.
- Add descriptions to every dataset for clarity.