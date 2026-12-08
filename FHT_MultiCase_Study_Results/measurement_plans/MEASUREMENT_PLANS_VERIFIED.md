# Measurement Plans - Verified Count

## Summary Table

| Case | System | Total | P-flow | P-inj | PMU | Current | Redundancy |
|------|--------|-------|--------|-------|-----|---------|------------|
| MS-1 (81 meas., v3) | IEEE 30 | 81 | 54 | 24 | 3 | 0 | 2.70 |
| MS-2 (77 meas., conc. v3) | IEEE 30 | 77 | 54 | 20 | 3 | 0 | 2.57 |
| MS-3 (43 meas., PSCC) | IEEE 30 | 43 | 25 | 13 | 2 | 3 | 1.43 |
| High Criticality | IEEE 118 | 201 | 152 | 46 | 3 | 0 | 1.70 |
| Low Criticality | IEEE 118 | 201 | 172 | 26 | 3 | 0 | 1.70 |
| Conservative High | IEEE 118 | 201 | 164 | 34 | 3 | 0 | 1.70 |
| Conservative Low | IEEE 118 | 201 | 179 | 19 | 3 | 0 | 1.70 |

## Measurement Types (from gera_dados_caso.py)

**Column 3 (index 3) in measurement file defines the type:**

- **Type 1 (P-flow):** Active power flow in line from-to
- **Type 2 (P-inj):** Active power injection at bus
- **Type 3 (PMU):** Voltage angle measurement by PMU
- **Type 7 (Current):** Line current measurement from-to

## IEEE 30-Bus Details

### MS-1 (81 meas., v3)
- **Composition:** 54 P-flow + 24 P-inj + 3 PMU = **81 total**
- **PMUs:** Buses 3, 15, 16 (C2 critical set)
- **Features:** Highest redundancy (2.70), 3 PMUs form C2

### MS-2 (77 meas., conc. v3)
- **Composition:** 54 P-flow + 20 P-inj + 3 PMU = **77 total**
- **PMUs:** Buses 3, 15, 16 (C2 critical set)
- **Features:** Concentrated strategy, redundancy 2.57

### MS-3 (43 meas., PSCC)
- **Composition:** 25 P-flow + 13 P-inj + 2 PMU + 3 Current = **43 total**
- **PMUs:** 2 buses
- **Features:** Low redundancy (1.43), includes 3 current measurements

## IEEE 118-Bus Details

**Common:** All 4 cases have 201 measurements, 3 PMUs (buses 5, 38, 65), redundancy 1.70

### High Criticality
- **Composition:** 152 P-flow + 46 P-inj + 3 PMU = **201 total**
- **Strategy:** More P-inj (46), fewer P-flow (152)

### Low Criticality
- **Composition:** 172 P-flow + 26 P-inj + 3 PMU = **201 total**
- **Strategy:** More P-flow (172), fewer P-inj (26)

### Conservative High Criticality
- **Composition:** 164 P-flow + 34 P-inj + 3 PMU = **201 total**
- **Strategy:** Balanced approach with safety margin

### Conservative Low Criticality
- **Composition:** 179 P-flow + 19 P-inj + 3 PMU = **201 total**
- **Strategy:** Maximum P-flow (179), minimum P-inj (19)

## Key Findings

1. **IEEE 30 v3 cases:** Unique feature of 3 PMUs forming C2 critical set
2. **IEEE 30 PSCC:** Only case with current measurements (3)
3. **IEEE 118:** All cases maintain exact 201 measurements, vary P-flow/P-inj ratio
4. **PMU locations (IEEE 118):** Buses 5, 38, 65 (consistent across all 4 cases)
5. **No reactive power (Q) measurements** - all measurements are active power or angles

**Verification method:** Direct count from measurement files using Python + validation with case_prepare()

**All totals verified:** File count = case_prepare() count for all 7 cases
