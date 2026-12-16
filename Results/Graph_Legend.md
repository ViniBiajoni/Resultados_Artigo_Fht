# Graph Legend - Comparative CDF Mapping

## IEEE 30-Bus Cases

| Symbol | Case ID | Measurements | Redundancy |
|--------|---------|--------------|------------|
| ○ Circle | **MS-1** | 81 | 2.70 |
| △ Triangle Up | **MS-2** | 77 | 2.57 |
| □ Square | **MS-3** | 43 | 1.43 |

## IEEE 118-Bus Cases

| Symbol | Case ID | Measurements | Redundancy |
|--------|---------|--------------|------------|
| ○ Circle | **MS-4** | 201 | 1.70 |
| △ Triangle Up | **MS-5** | 201 | 1.70 |
| □ Square | **MS-6** | 201 | 1.70 |
| ◇ Diamond | **MS-7** | 201 | 1.70 |

## Color Palette by Case

| Case ID | Description | Color (Hex) | RGB |
|---------|-------------|-------------|-----|
| MS-1 | 81 meas., v3 | #6BAED6 | Light Blue |
| MS-2 | 77 meas., conc. v3 | #FD8D3C | Orange |
| MS-3 | 43 meas., PSCC | #74C476 | Green |
| MS-4 | High Criticality | #FC4E2A | Red |
| MS-5 | Low Criticality | #9E9AC8 | Purple |
| MS-6 | Conservative High | #A1887F | Brown |
| MS-7 | Conservative Low | #EC407A | Pink |

## Technical Details

### Measurement Types (All Cases)
- **P-flow:** Active power flow in transmission lines (Type 1)
- **P-inj:** Active power injection at buses (Type 2)
- **PMU:** Voltage angle measurements via Phasor Measurement Units (Type 3)
- **Current:** Line current magnitude (Type 7, only in MS-3)

### Recommendation for Publications
When referencing the comparative CDF plots, use this table as a figure caption:

> "Figure X shows the cumulative distribution function (CDF) for the First Hitting Time (FHT) comparison. Circle (○) represents MS-1 (81 measurements, IEEE 30-bus), triangle up (△) represents MS-2 (77 measurements, IEEE 30-bus), square (□) represents MS-3 (43 measurements, IEEE 30-bus), and diamond (◇) represents MS-7 (201 measurements, IEEE 118-bus conservative low strategy). See legend for complete case mapping and color associations."
