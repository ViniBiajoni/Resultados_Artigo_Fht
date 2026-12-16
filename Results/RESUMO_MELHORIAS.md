# Refined Graphics Specifications - FHT Distribution Plots

**Date:** 2026-12-14 18:15  
**Output folder:** `graphics_refined/`

---

## ✅ Implemented Specifications

### 1. ✓ Unified Vertical Scale (Y-Axis) by Type

**IEEE 30-Bus:**
- max_y = **11,956** (identical for all 3 cases)
- max_x = **51**
- x_step = **5**

**IEEE 118-Bus:**
- max_y = **21,691** (identical for all 4 cases)
- max_x = **57**
- x_step = **5**

**Result:** Plots of the same type can now be compared visually side-by-side with identical scales.

---

### 2. ✓ X-Axis: Uniform Step, Starting at 1

**PMF (bar charts):**
- X-axis starts at **1** (not 0)
- Uniform step: **5** for both types
- Ticks: 1, 6, 11, 16, 21, 26, ...

**CDF (line plots):**
- X-axis starts at **0** (maintained to include CDF(0) = 0)
- Natural continuity of cumulative function

---

### 3. ✓ NO Titles

**Before:**
```
"PMF - ieee30_81med_v3"
"(81 measurements, R=2.70, 100,000 simulations)"
```

**After:**
- **No titles** on plots
- Only axis labels

---

### 4. ✓ NO Complete Frame

**Removed:**
- `spines['top']` → invisible
- `spines['right']` → invisible

**Maintained:**
- `spines['bottom']` → visible (X-axis)
- `spines['left']` → visible (Y-axis)

**Result:** Clean appearance, focus on data.

---

### 5. ✓ Comparative CDF: Different Symbols

**IEEE 30-Bus:**
- 🔵 Circle (**○**) → MS-1 (81 meas., v3)
- 🔺 Triangle Up (**△**) → MS-2 (77 meas., conc. v3)
- 🔲 Square (**□**) → MS-3 (43 meas., PSCC)

**IEEE 118-Bus:**
- 🔵 Circle (**○**) → MS-4 (High Criticality)
- 🔺 Triangle Up (**△**) → MS-5 (Low Criticality)
- 🔲 Square (**□**) → MS-6 (Conservative High)
- 🔶 Diamond (**◇**) → MS-7 (Conservative Low)

**Implementation:**
```python
SYMBOLS_CDF = {
    'ieee30_81med_v3': ('o', 'circle'),           # MS-1
    'ieee30_77med_conc_v3': ('^', 'triangle up'), # MS-2
    'ieee30_43med_PSCC': ('s', 'square'),          # MS-3
    'ieee118_high_criticality': ('o', 'circle'),   # MS-4
    'ieee118_low_criticality': ('^', 'triangle up'), # MS-5
    'ieee118_conservative_high_criticality': ('s', 'square'), # MS-6
    'ieee118_conservative_low_criticality': ('D', 'diamond'), # MS-7
}
```

---

### 6. ✓ Comparative CDF: NO Legend on Plot

**Before:**
- Legend inside plot (upper right corner)

**After:**
- **No legend** on plot
- Legend in separate file: `Graph_Legend.md`

---

### 7. ✓ Larger Font on Y-Axis

**Configuration:**
```python
plt.rcParams['ytick.labelsize'] = 14  # Was 10
plt.rcParams['xtick.labelsize'] = 12  # Was 10
plt.rcParams['axes.labelsize'] = 14   # Was 11
```

**Result:** Y-axis labels more readable for publication.

---

## 📊 Generated Files

### Individual PMF (7 cases)
1. `MS-1_PMF.png` (ieee30_81med_v3)
2. `MS-2_PMF.png` (ieee30_77med_conc_v3)
3. `MS-3_PMF.png` (ieee30_43med_PSCC)
4. `MS-4_PMF.png` (ieee118_high_criticality)
5. `MS-5_PMF.png` (ieee118_low_criticality)
6. `MS-6_PMF.png` (ieee118_conservative_high_criticality)
7. `MS-7_PMF.png` (ieee118_conservative_low_criticality)

### Individual CDF (7 cases)
1. `MS-1_CDF.png` (ieee30_81med_v3)
2. `MS-2_CDF.png` (ieee30_77med_conc_v3)
3. `MS-3_CDF.png` (ieee30_43med_PSCC)
4. `MS-4_CDF.png` (ieee118_high_criticality)
5. `MS-5_CDF.png` (ieee118_low_criticality)
6. `MS-6_CDF.png` (ieee118_conservative_high_criticality)
7. `MS-7_CDF.png` (ieee118_conservative_low_criticality)

### Comparative CDFs (2 files)
1. `comparison_CDF_IEEE30.png` (3 cases overlaid: MS-1, MS-2, MS-3)
2. `comparison_CDF_IEEE118.png` (4 cases overlaid: MS-4, MS-5, MS-6, MS-7)

### Documentation
- `Graph_Legend.md` → Symbol-to-case mapping + colors

**Total:** **17 files** (14 PNG + 1 MD + 2 comparatives)

---

## 📐 Technical Specifications

### Resolution
- **300 DPI** (publication-ready)
- Format: PNG

### Dimensions
- Width: 10 inches
- Height: 6 inches
- Final size: ~3000 x 1800 pixels

### Typography
- Font family: Default matplotlib (DejaVu Sans)
- Sizes:
  - Axes labels: **14 pt**
  - Y-axis ticks: **14 pt**
  - X-axis ticks: **12 pt**

### Grid
- Horizontal only (`axis='y'`)
- Alpha: 0.3
- Style: solid line

---

## 📝 Graph_Legend.md File

Contains 3 tables:

1. **IEEE 30-Bus:** Symbol → Case ID
2. **IEEE 118-Bus:** Symbol → Case ID
3. **Colors by Case:** Case ID → Hex Color

**Recommended usage:**
> Include Graph_Legend.md content as a figure caption in paper/report when referencing comparative CDF plots.

---

## 🔄 Comparison: Before vs After

| Aspect | Before | After |
|--------|--------|-------|
| **Y-scale** | Independent per case | Unified by type |
| **X-axis (PMF)** | Variable | Fixed, starts at 1 |
| **Title** | Yes | **No** |
| **Frame** | Complete (4 sides) | L-shape only |
| **CDF symbols** | Lines only | **Lines + markers** |
| **CDF legend** | Inside plot | **Separate .md file** |
| **Y-axis font** | 10 pt | **14 pt** |

---

## ✅ Conformance Checklist

- [x] Unified Y-scale by type (IEEE 30 vs IEEE 118)
- [x] X-axis: uniform step, starts at 1 (PMF)
- [x] NO titles
- [x] NO complete frame (L-shape only)
- [x] Comparative CDF: different symbols
- [x] Comparative CDF: NO legend on plot
- [x] Larger font on Y-axis (14 pt)
- [x] Legend in separate .md file
- [x] 300 DPI resolution
- [x] Horizontal grid only

---

## 📂 Folder Structure

```
Resultados_Artigo_Fht/
├── Results/
│   ├── MS-1_PMF.png
│   ├── MS-1_CDF.png
│   ├── MS-2_PMF.png
│   ├── MS-2_CDF.png
│   ├── MS-3_PMF.png
│   ├── MS-3_CDF.png
│   ├── MS-4_PMF.png
│   ├── MS-4_CDF.png
│   ├── MS-5_PMF.png
│   ├── MS-5_CDF.png
│   ├── MS-6_PMF.png
│   ├── MS-6_CDF.png
│   ├── MS-7_PMF.png
│   ├── MS-7_CDF.png
│   ├── comparison_CDF_IEEE30.png
│   ├── comparison_CDF_IEEE118.png
│   └── Graph_Legend.md
│
└── MultiCase_Study_Results/
    └── topology_plots/
        ├── MS-1_topology.png
        ├── MS-2_topology.png
        ├── ...
```

---

## 🎨 Color Palette

| Case ID | Color (Hex) | RGB |
|---------|-------------|-----|
| MS-1 | #6BAED6 | Light Blue |
| MS-2 | #FD8D3C | Orange |
| MS-3 | #74C476 | Green |
| MS-4 | #FC4E2A | Red |
| MS-5 | #9E9AC8 | Purple |
| MS-6 | #A1887F | Brown |
| MS-7 | #EC407A | Pink |

---

## 🚀 Usage Guide

### For Papers/Articles
1. Use individual plots (PMF or CDF) from `Results/`
2. Cite colors/symbols using `Graph_Legend.md` table
3. Example caption:
   > "Figure X: First Hitting Time (FHT) cumulative distribution function (CDF) for IEEE 30-bus systems. Circle (○) represents MS-1 (81 measurements, redundancy 2.70), triangle up (△) represents MS-2 (77 measurements, redundancy 2.57), and square (□) represents MS-3 (43 measurements, redundancy 1.43). See Graph Legend for complete case mapping."

### For Presentations
1. Use comparative plots: `comparison_CDF_IEEE30.png` or `comparison_CDF_IEEE118.png`
2. Add slide with table from `Graph_Legend.md`
3. Highlight symbols with laser pointer

---

## 📧 Generation Script

**File:** `generate_refined_graphics.py`

**Run again:**
```bash
python generate_refined_graphics.py
```

**Execution time:** ~30 seconds

---

**Generated:** 2026-12-14 18:15:52  
**Status:** ✅ All specifications implemented
