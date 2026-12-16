# FHT Multi-Case Study - Consolidated Results

## Executive Summary

This study evaluates **First Hitting Time (FHT)** to observability loss across 7 measurement configurations using Monte Carlo simulation (1.4 million total simulations). FHT quantifies system robustness by measuring how many Measurement Unit Errors (MUEs) occur before the first loss of observability.

**Key Finding:** IEEE 30-bus systems with high redundancy (2.70) achieve mean FHT of 32.53 MUEs, while IEEE 118-bus systems with lower redundancy (1.70) achieve mean FHT of 7.97-12.25 MUEs depending on measurement placement strategy.

---

## Study Configuration

### Systems Analyzed

| Case ID | System | Measurements | Redundancy | PMU Locations | Simulations |
|---------|--------|--------------|------------|---------------|-------------|
| **MS-1** | IEEE 30-bus | 81 (v3) | 2.70 | 3, 15, 16 | 100,000 |
| **MS-2** | IEEE 30-bus | 77 (conc. v3) | 2.57 | 3, 15, 16 | 100,000 |
| **MS-3** | IEEE 30-bus | 43 (PSCC) | 1.43 | (2 PMUs) | 100,000 |
| **MS-4** | IEEE 118-bus | 201 (high crit.) | 1.70 | 5, 38, 65 | 200,000 |
| **MS-5** | IEEE 118-bus | 201 (low crit.) | 1.70 | 5, 38, 65 | 200,000 |
| **MS-6** | IEEE 118-bus | 201 (cons. high) | 1.70 | 5, 38, 65 | 200,000 |
| **MS-7** | IEEE 118-bus | 201 (cons. low) | 1.70 | 5, 38, 65 | 200,000 |

### Measurement Types

All measurement plans use **active power measurements only**:
- **P-flow:** Active power flow in transmission lines (Type 1)
- **P-inj:** Active power injection at buses (Type 2)
- **PMU:** Voltage angle measurements via Phasor Measurement Units (Type 3)
- **Current:** Line current magnitude (Type 7, only in MS-3)

**No reactive power (Q) measurements** are used in any configuration.

---

## Results Summary

### Statistical Results

| Case | System | Mean FHT (k̄) | Std Dev (σ) | Min | Max | Median | 95th %ile |
|------|--------|---------------|-------------|-----|-----|--------|-----------|
| MS-1 (81 v3) | IEEE 30 | **32.53** | 8.14 | 1 | 49 | 33 | 46 |
| MS-2 (77 conc v3) | IEEE 30 | **21.42** | 8.79 | 1 | 48 | 21 | 37 |
| MS-3 (43 PSCC) | IEEE 30 | **10.47** | 6.17 | 1 | 32 | 9 | 23 |
| MS-4 (high crit.) | IEEE 118 | **9.47** | 6.90 | 1 | 48 | 8 | 23 |
| MS-5 (low crit.) | IEEE 118 | **7.97** | 6.11 | 1 | 48 | 7 | 20 |
| MS-6 (cons. high) | IEEE 118 | **11.24** | 7.15 | 1 | 48 | 10 | 25 |
| MS-7 (cons. low) | IEEE 118 | **12.25** | 8.14 | 1 | 60 | 11 | 28 |

### Key Observations

1. **Redundancy Impact:**
   - High redundancy (2.70, MS-1) → mean FHT = 32.53 MUEs
   - Medium redundancy (2.57, MS-2) → mean FHT = 21.42 MUEs (-34%)
   - Low redundancy (1.43, MS-3) → mean FHT = 10.47 MUEs (-68%)

2. **IEEE 118-bus Measurement Strategy Impact:**
   - Conservative Low (179 P-flow, 19 P-inj): **12.25 MUEs** (best)
   - Conservative High (164 P-flow, 34 P-inj): 11.24 MUEs
   - High Criticality (152 P-flow, 46 P-inj): 9.47 MUEs
   - Low Criticality (172 P-flow, 26 P-inj): 7.97 MUEs (worst)

3. **System Size Effect:**
   - IEEE 30-bus systems achieve 2-3x higher FHT than IEEE 118-bus systems at comparable redundancy levels
   - Larger systems are more vulnerable to cascading observability loss

---

## Measurement Plan Details

### IEEE 30-Bus Configurations

#### MS-1 (81 meas., v3)
- **Composition:** 54 P-flow + 24 P-inj + 3 PMU
- **PMUs:** Buses 3, 15, 16 (C2 critical set - 2 angles for observability)
- **Redundancy:** 2.70 (highest)
- **Strategy:** Maximum coverage with 3-PMU C2 configuration

#### MS-2 (77 meas., conc. v3)
- **Composition:** 54 P-flow + 20 P-inj + 3 PMU
- **PMUs:** Buses 3, 15, 16 (C2 critical set)
- **Redundancy:** 2.57
- **Strategy:** Concentrated placement, reduced P-inj by 4

#### MS-3 (43 meas., PSCC)
- **Composition:** 25 P-flow + 13 P-inj + 2 PMU + 3 Current
- **PMUs:** 2 buses
- **Redundancy:** 1.43 (minimal)
- **Strategy:** Sparse configuration, only case with current measurements

### IEEE 118-Bus Configurations

All 4 cases share:
- Total measurements: 201
- PMU locations: Buses 5, 38, 65
- Redundancy: 1.70

**Differentiating factor:** P-flow vs P-inj ratio

| Case | P-flow | P-inj | PMU | Strategy |
|------|--------|-------|-----|----------|
| High Criticality | 152 | 46 | 3 | More injection measurements (46) |
| Low Criticality | 172 | 26 | 3 | More flow measurements (172) |
| Conservative High | 164 | 34 | 3 | Balanced with safety margin |
| Conservative Low | 179 | 19 | 3 | Maximum flow, minimum injection |

**Result:** Conservative Low strategy (max P-flow) achieves best robustness (12.25 MUEs).

---

## Methodology

### Simulation Framework

- **MUE Model:** Uniform random failures, independence assumption
- **Observability Test:** Rank-based Jacobian analysis after each failure
- **Stopping Condition:** First loss of observability
- **Sample Size:** 100k (IEEE 30) / 200k (IEEE 118) realizations per case
- **Implementation:** Numba-accelerated Python (gera_dados_caso.py)

### Verification

- Measurement counts: Python-verified via case_prepare() function
- PMU detection: Direct file parsing with format validation
- Statistical convergence: Standard errors < 3% of mean for all cases

---

## Deliverables

This repository contains:

1. **measurement_plans/**
   - MEASUREMENT_PLANS_VERIFIED.md - Detailed composition of all 7 plans

2. **	opology_plots/**
   - 7 network topology visualizations with measurement type overlays
   - Color coding: Red (PMU), Orange (P-inj), Green (P-flow), Gray (no meas.)

3. **igures/**
   - Probability Mass Functions (PMF) - normalized and count versions
   - Cumulative Distribution Functions (CDF) starting from origin
   - Comparison plots (IEEE 30 vs IEEE 118 cases)
   - 300 DPI publication-ready graphics

4. **eports/**
   - This consolidated results document
   - JSON files with complete simulation data

---

## References

- **Power Systems:** Matpower case files (IEEE 30-bus, IEEE 118-bus)
- **State Estimation:** gera_dados_caso.py framework
- **Simulation:** 1.4 million Monte Carlo realizations
- **Graphics:** Matplotlib with article-standard notation

---

## Citation

If you use this study in research, please cite:

> Multi-Case Study of First Hitting Time to Observability Loss in Power System State Estimation (2024)
> IEEE 30-bus and IEEE 118-bus systems, Monte Carlo analysis with 1.4M simulations

---

## Contact

For questions about measurement plans, simulation methodology, or result interpretation, please open an issue in this repository.

**Generated:** 2026-12-08 18:34
