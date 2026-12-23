# Power Distribution Network Optimization

Comparative research archive on distributed generation (DG) sizing and allocation in radial power distribution networks, using the IEEE 85-bus test system as described in the supplied 2023 report.

## Objective

Evaluate metaheuristic optimization approaches for reducing real and reactive power losses, improving power factor, and enhancing voltage stability.

## Reported results

| Metric | Proposed method | Comparator | Reported p-value |
|---|---|---|---|
| Real power loss | HBA: 161.52 kW | WOA: 167.28 kW | 0.0236 |
| Reactive power loss | GWOA: 96.12 kVAr | WOA: 100.11 kVAr | 0.0432 |
| Power factor | ROA: 0.8593 | LFDA: 0.8495 | 0.001 |
| Voltage stability | POA: 0.8061 | AOA: 0.7985 | 0.644 |

Values are transcribed from the report conclusions, not independently reproduced. The voltage-stability difference is not statistically significant at the 0.05 level, despite stronger wording elsewhere in the report. Some report sections contain inconsistent labels and values; consult the original documents.

## Methodology

1. Define distribution network and load-flow inputs.
2. Evaluate the uncompensated network.
3. Search for suitable DG locations and sizes using the compared algorithms.
4. Evaluate network performance and compare results statistically.

The report describes MATLAB scripts, G*Power sample-size calculation and statistical comparisons. Seven samples per group are reported.

## Repository contents

| Path | Contents |
|---|---|
| [docs/project-report.pdf](docs/project-report.pdf) | Original 59-page project report |
| [docs/studies/](docs/studies/) | Four original study documents |
| [data/original/](data/original/) | Original Excel workbooks |
| [data/csv/](data/csv/) | Cached cell-value exports for inspection |
| [results/spss/](results/spss/) | Five original SPSS Viewer files |
| [assets/figures/](assets/figures/) | Images extracted from study documents |

## How to use

Open the PDF for the full methodology and references. Open the XLSX files in Excel or compatible software to inspect the original tables and charts. CSV files can be viewed directly on GitHub; they do not preserve formulas, charts or formatting. Open SPV files using IBM SPSS Statistics Viewer. Original SPV filenames are retained because their exact study mapping has not been verified.

## Reproducibility status

This is a research and results archive, not a runnable optimization implementation. No MATLAB source scripts, complete executable simulation model or verified reproduction environment were supplied. The first workbook also contains a CMOS sheet, retained for archival completeness but not treated as DG evidence.

## Attribution and permissions

Original report: **Janhvi Singh**, Saveetha School of Engineering, Saveetha Institute of Medical and Technical Sciences, April 2023. Supervisors listed: Dr. N. Anbuselvan and Dr. T. Yuvaraj. See the original report for chapter-level authorship and references.

Repository packaging does not imply authorship of the original research. No open-source license has been assigned because redistribution rights were not established. Obtain permission from the relevant rights holders before public publication. The original documents may contain author contact information and institutional details; review them before publishing.
