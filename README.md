# Regional Healthcare Coverage Gap Map

## Project Overview

This project produces a comparative regional coverage index by measuring how many health facilities exist relative to the number of settlements in each of Ghana's 16 administrative regions. Regions are then classified into five coverage tiers ranging from Critically underserved to Well served, generating a decision-ready choropleth layer that planners, district health offices, and development partners can use to identify and prioritise regions with the greatest structural gaps in health service provision.

---

## Coordinate Reference System

All layers are in **EPSG:25000 (Accra / Ghana National Grid)**. No reprojection was required. All spatial joins and counts use the native projection.

---

## Input Layers

| Layer | File | Geometry | CRS | Features |
|---|---|---|---|---|
| Administrative regions | admin_regions.gpkg | Polygon | EPSG:25000 | 16 |
| Health facilities | health_facilities.gpkg | Point | EPSG:25000 | 1,905 |
| Settlements | settlements.gpkg | Point | EPSG:25000 | 25,342 |

---

## Processing Workflow

### Step 1 — Count health facilities per region
**Count Points in Polygon** (native:countpointsinpolygon) was applied with `admin_regions.gpkg` as the polygon layer and `health_facilities.gpkg` as the points layer. The count field was named `HF_COUNT`. Output saved as `admin_hf_count.gpkg`.

### Step 2 — Count settlements per region
A second **Count Points in Polygon** pass used `admin_hf_count.gpkg` as the polygon layer and `settlements.gpkg` as the points layer, adding `SETTLE_COUNT`. Output saved as `admin_hf_settle_count.gpkg`.

### Step 3 — Compute facilities per 1,000 settlements
A **Field Calculator** pass added `HF_PER_1000_SETTLE`:

```
("HF_COUNT" / "SETTLE_COUNT") * 1000
```

### Step 4 — Classify regions into coverage tiers
A second field calculator pass added `COVERAGE_CLASS` (text, 30 characters):

```
CASE
  WHEN "HF_PER_1000_SETTLE" >= 100 THEN 'Well served'
  WHEN "HF_PER_1000_SETTLE" >= 60  THEN 'Average coverage'
  WHEN "HF_PER_1000_SETTLE" >= 40  THEN 'Below average coverage'
  WHEN "HF_PER_1000_SETTLE" >= 15  THEN 'Underserved'
  ELSE 'Critically underserved'
END
```

Output saved through intermediate layers (`healthcare_coverage_gap.gpkg`, `healthcare_coverage_gap_tmp.gpkg`) and finalised as `healthcare_coverage_gap_final.gpkg`.

---

## Output Layers

| Layer | File | Features | Key Fields |
|---|---|---|---|
| HF count per region | admin_hf_count.gpkg | 16 | adm1_name, HF_COUNT |
| HF and settlement counts | admin_hf_settle_count.gpkg | 16 | adm1_name, HF_COUNT, SETTLE_COUNT |
| Final coverage index | healthcare_coverage_gap_final.gpkg | 16 | adm1_name, HF_COUNT, SETTLE_COUNT, HF_PER_1000_SETTLE, COVERAGE_CLASS |

---

## Key Findings

| Region | HF count | Settlements | HF per 1,000 settlements | Coverage class |
|---|---|---|---|---|
| Greater Accra | 819 | 396 | 2,068.2 | Well served |
| Volta | 191 | 1,825 | 104.7 | Well served |
| Central | 142 | 1,926 | 73.7 | Average coverage |
| Western | 109 | 1,432 | 76.1 | Average coverage |
| Savannah | 15 | 1,026 | 14.6 | Critically underserved |
| Upper East | 39 | 3,612 | 10.8 | Critically underserved |
| Upper West | 32 | 1,943 | 16.5 | Critically underserved |
| Northern East | 5 | 827 | 6.0 | Critically underserved |

Four regions (Savannah, Upper East, Upper West, Northern East) are classified as Critically underserved. Greater Accra's index of 2,068 facilities per 1,000 settlements is an outlier driven by its high urban facility density relative to a small settlement footprint.

---

## Symbology

`healthcare_coverage_gap_final.gpkg` is styled using a **categorised renderer** on `COVERAGE_CLASS` with five distinct colours: dark red for Critically underserved, orange for Underserved, amber for Below average coverage, light green for Average coverage, and dark green for Well served. Health facilities are overlaid as small black dots for reference.

---

## Project File

`Regional_Healthcare_Coverage_Gap.qgz` — saved with relative paths. All layers load without broken links on any machine that preserves the folder structure.
