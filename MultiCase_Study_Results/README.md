# FHT Multi-Case Study Results

[![Simulations](https://img.shields.io/badge/simulations-1.4M-blue)]()
[![Systems](https://img.shields.io/badge/systems-IEEE%2030%20%26%20118-green)]()
[![Cases](https://img.shields.io/badge/cases-7-orange)]()

## Overview

This repository contains comprehensive results from a **First Hitting Time (FHT)** multi-case study analyzing observability robustness in power system state estimation. FHT measures how many Measurement Unit Errors (MUEs) occur before the first loss of observability, providing a quantitative metric for system resilience.

### Key Results

| System | Config | Mean FHT | Redundancy |
|--------|--------|----------|------------|
| IEEE 30-bus | 81 meas. (v3) | **32.53 ± 8.14** | 2.70 |
| IEEE 30-bus | 77 meas. (conc. v3) | **21.42 ± 8.79** | 2.57 |
| IEEE 30-bus | 43 meas. (PSCC) | **10.47 ± 6.17** | 1.43 |
| IEEE 118-bus | High Criticality | **9.47 ± 6.90** | 1.70 |
| IEEE 118-bus | Low Criticality | **7.97 ± 6.11** | 1.70 |
| IEEE 118-bus | Conservative High | **11.24 ± 7.15** | 1.70 |
| IEEE 118-bus | Conservative Low | **12.25 ± 8.14** | 1.70 |

## Repository Structure

\\\
FHT_MultiCase_Study_Results/
├── measurement_plans/
│   └── MEASUREMENT_PLANS_VERIFIED.md    # Detailed measurement configurations
├── topology_plots/
│   ├── ieee30_81med_v3_topology.png     # Network visualizations
│   ├── ieee30_77med_conc_v3_topology.png
│   ├── ieee30_43med_PSCC_topology.png
│   ├── ieee118_high_criticality_topology.png
│   ├── ieee118_low_criticality_topology.png
│   ├── ieee118_conservative_high_topology.png
│   └── ieee118_conservative_low_topology.png
├── figures/
│   ├── *_pmf_probability.png            # Probability mass functions
│   ├── *_pmf_count.png                  # Count-based distributions
│   ├── *_cdf.png                        # Cumulative distributions
│   ├── comparison_ieee30_cases.png      # Comparative analysis
│   └── comparison_ieee118_cases.png
└── reports/
    └── CONSOLIDATED_RESULTS.md          # Complete analysis report
\\\

## Highlights

### 🎯 7 Test Cases
- 3 IEEE 30-bus configurations (varying redundancy: 1.43 - 2.70)
- 4 IEEE 118-bus configurations (varying P-flow/P-inj strategies)

### 🔬 1.4 Million Simulations
- 100,000 simulations per IEEE 30-bus case
- 200,000 simulations per IEEE 118-bus case

### 📊 Publication-Ready Graphics
- Probability mass functions (normalized + count versions)
- Cumulative distribution functions
- Network topology plots with measurement type visualization
- 300 DPI resolution, article-standard notation

### ✅ Verified Measurement Plans
- Python-verified measurement counts using \case_prepare()\
- No reactive power measurements (active power only)
- PMU locations validated by direct file parsing

## Key Findings

1. **Redundancy is critical:** Systems with 2.70 redundancy achieve 3x higher FHT compared to 1.43 redundancy (32.53 vs 10.47 MUEs)

2. **Measurement strategy matters:** For IEEE 118-bus at constant redundancy (1.70), Conservative Low strategy (179 P-flow, 19 P-inj) outperforms Low Criticality (172 P-flow, 26 P-inj) by 54% (12.25 vs 7.97 MUEs)

3. **System size effect:** IEEE 118-bus systems are more vulnerable to cascading observability loss than IEEE 30-bus systems at comparable redundancy

4. **C2 configuration:** IEEE 30-bus v3 cases use 3 PMUs (buses 3, 15, 16) forming a C2 critical set (2 angles for observability)

## Measurement Types

All configurations use **active power measurements only**:
- **P-flow:** Active power flow in transmission lines
- **P-inj:** Active power injection at buses  
- **PMU:** Voltage angle measurements
- **Current:** Line current magnitude (only in MS-3)

**No reactive power (Q) measurements** are present in any configuration.

## Usage

### View Results
1. Read [CONSOLIDATED_RESULTS.md](reports/CONSOLIDATED_RESULTS.md) for complete analysis
2. View [MEASUREMENT_PLANS_VERIFIED.md](measurement_plans/MEASUREMENT_PLANS_VERIFIED.md) for configuration details
3. Explore topology plots in \	opology_plots/\ to see measurement placement
4. Review statistical distributions in \igures/\

### Graphics Legend

**Topology Plots:**
- 🔴 Red nodes: PMU locations
- 🟠 Orange nodes: P-injection measurements
- 🟢 Green nodes: P-flow measurements only
- ⚪ Gray nodes: No measurements

**Distribution Plots:**
- X-axis: Number of MUEs until first loss of observability (N_FHT)
- Y-axis: Probability (PMF) or Cumulative probability (CDF)

## Methodology

- **MUE Model:** Uniform random failures with independence assumption
- **Observability Test:** Rank-based Jacobian analysis
- **Stopping Condition:** First loss of observability
- **Implementation:** Numba-accelerated Python using \gera_dados_caso.py\
- **Verification:** All measurements counts validated via \case_prepare()\ function

## Citation

If you use these results in your research, please cite:

\\\ibtex
@misc{fht_multicase_2024,
  title={Multi-Case Study of First Hitting Time to Observability Loss in Power System State Estimation},
  author={},
  year={2024},
  note={1.4M Monte Carlo simulations on IEEE 30-bus and IEEE 118-bus systems}
}
\\\

## License

[Specify your license here]

## Contact

For questions or collaboration opportunities, please open an issue in this repository.

---

**Last Updated:** 2026-12-08
