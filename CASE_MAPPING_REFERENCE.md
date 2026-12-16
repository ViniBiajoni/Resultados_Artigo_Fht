# Case Mapping Reference

This document maps the new case IDs (MS-1 through MS-7) to their technical identifiers used in file names and configurations.

## IEEE 30-Bus Cases

| Case ID | Technical Name | Measurements | Redundancy | File Name Prefix |
|---------|----------------|--------------|------------|------------------|
| **MS-1** | ieee30_81med_v3 | 81 | 2.70 | MS-1 |
| **MS-2** | ieee30_77med_conc_v3 | 77 | 2.57 | MS-2 |
| **MS-3** | ieee30_43med_PSCC | 43 | 1.43 | MS-3 |

## IEEE 118-Bus Cases

| Case ID | Technical Name | Measurements | Redundancy | File Name Prefix |
|---------|----------------|--------------|------------|------------------|
| **MS-4** | ieee118_high_criticality | 201 | 1.70 | MS-4 |
| **MS-5** | ieee118_low_criticality | 201 | 1.70 | MS-5 |
| **MS-6** | ieee118_conservative_high_criticality | 201 | 1.70 | MS-6 |
| **MS-7** | ieee118_conservative_low_criticality | 201 | 1.70 | MS-7 |

## File Naming Convention

All files now follow the standardized format:

- **PMF plots:** `MS-X_PMF.png` (Probability Mass Function)
- **CDF plots:** `MS-X_CDF.png` (Cumulative Distribution Function)
- **Topology plots:** `MS-X_topology.png` (Network topology visualization)
- **Measurement files:** `MS-X.med` or `MS-X.txt` (Measurement plans)

**Examples:**
- `MS-1_PMF.png` → Probability mass function for MS-1 (IEEE 30-bus v3, 81 measurements)
- `MS-4_topology.png` → Network topology for MS-4 (IEEE 118-bus high criticality)
- `comparison_CDF_IEEE30.png` → Comparative CDF overlay (MS-1, MS-2, MS-3)
- `comparison_CDF_IEEE118.png` → Comparative CDF overlay (MS-4, MS-5, MS-6, MS-7)

## Measurement Plan Characteristics

### MS-1: 81 Measurements, v3
- **System:** IEEE 30-bus
- **Composition:** 54 P-flow + 24 P-inj + 3 PMU
- **Redundancy:** 2.70 (highest)
- **PMU Locations:** Buses 3, 15, 16
- **Strategy:** Maximum coverage with critical set configuration

### MS-2: 77 Measurements, Concentrated v3
- **System:** IEEE 30-bus
- **Composition:** 54 P-flow + 20 P-inj + 3 PMU
- **Redundancy:** 2.57
- **PMU Locations:** Buses 3, 15, 16
- **Strategy:** Concentrated placement (4 fewer injections than MS-1)

### MS-3: 43 Measurements, PSCC
- **System:** IEEE 30-bus
- **Composition:** 25 P-flow + 13 P-inj + 2 PMU + 3 Current
- **Redundancy:** 1.43 (minimal)
- **PMU Locations:** 2 buses
- **Strategy:** Sparse configuration, includes current measurements

### MS-4: High Criticality
- **System:** IEEE 118-bus
- **Composition:** 152 P-flow + 46 P-inj + 3 PMU
- **Redundancy:** 1.70
- **PMU Locations:** Buses 5, 38, 65
- **Strategy:** More injection measurements (46)

### MS-5: Low Criticality
- **System:** IEEE 118-bus
- **Composition:** 172 P-flow + 26 P-inj + 3 PMU
- **Redundancy:** 1.70
- **PMU Locations:** Buses 5, 38, 65
- **Strategy:** More flow measurements (172)

### MS-6: Conservative High
- **System:** IEEE 118-bus
- **Composition:** 164 P-flow + 34 P-inj + 3 PMU
- **Redundancy:** 1.70
- **PMU Locations:** Buses 5, 38, 65
- **Strategy:** Balanced approach with safety margin

### MS-7: Conservative Low
- **System:** IEEE 118-bus
- **Composition:** 179 P-flow + 19 P-inj + 3 PMU
- **Redundancy:** 1.70
- **PMU Locations:** Buses 5, 38, 65
- **Strategy:** Maximum P-flow, minimum P-inj (best robustness: 12.25 MUEs)

## Directory Structure

```
Resultados_Artigo_Fht/
├── MeasurementPlans/
│   ├── MS-1.med
│   ├── MS-2.txt
│   ├── MS-3.txt
│   ├── MS-4.med
│   ├── MS-5.med
│   ├── MS-7.med
│   ├── MS-8.med
│   └── MEASUREMENT_PLANS_VERIFIED.md
│
├── Results/
│   ├── MS-1_PMF.png
│   ├── MS-1_CDF.png
│   ├── MS-2_PMF.png
│   ├── MS-2_CDF.png
│   ├── ... (all 7 cases × 2 plot types)
│   ├── comparison_CDF_IEEE30.png
│   ├── comparison_CDF_IEEE118.png
│   └── Graph_Legend.md
│
├── MultiCase_Study_Results/
│   ├── reports/
│   │   └── CONSOLIDATED_RESULTS.md
│   ├── measurement_plans/
│   ├── topology_plots/
│   │   ├── MS-1_topology.png
│   │   ├── MS-2_topology.png
│   │   ├── ... (all 7 cases)
│   │
│   └── README.md
│
├── README.md
└── CASE_MAPPING_REFERENCE.md (this file)
```

## Notes

- All files now use the **MS-X** standardized nomenclature for consistency
- Technical identifiers (ieee30_81med_v3, etc.) are preserved in documentation for scientific accuracy
- Measurement plan files in `MeasurementPlans/` already followed MS-X naming convention
- Publication materials should reference cases using MS-X notation with technical details provided in captions
