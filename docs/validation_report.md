# Validation report

**Date:** 26 December 2026
**Tested on:** Linux, Python 3.13.18, in a new environment built from `requirements.txt` (pandas 3.1.2, NumPy 2.5.5, SciPy 1.18.1, statsmodels 0.15.0, Matplotlib 3.11.2). The analysis also gave the same results with pandas 2.3.3.

The checks and edits were carried out with an AI assistant (Claude, Anthropic).

## Passed

| Check | Result |
| --- | --- |
| Four analysis scripts, run in the README order | All finish without errors |
| Reported results | 55 of 55 checked entries in the README and paper match recalculated values: Tables 2, 3 and 4, the main Cox hazard ratios, and the headline rates and medians |
| Figures | Re-running the scripts gives the same dashboard image, GIF and Figure 3. Figures 2 and 4 differ in under 1% of pixels, which is consistent with text drawing. The original images were kept |
| Power BI model, read with `pbixray` | 1 fact table, 7 dimensions, 7 one-to-many single-direction relationships and 10 DAX measures, as described |
| Workbook against Power BI fact table | Same 2,509 unique patients and the same values in shared columns. The workbook writes "Unknown" where the Power BI table leaves seven text columns blank |
| Web dashboard (`index.html`) in Chrome | No script errors. Totals and all four nodal filters match the Python results |
| Links and image paths inside the repository | All point to files that exist |
| Paper (PDF) | 13 of 14 pages look identical to the original. Page 13 changed only in the repository address |
| Paper (Word) | Only the repository address changed |
| Privacy | No names, dates of birth, contact details or passwords found in the files searched |

## Changes made

1. Added `imageio` to `requirements.txt`. Without it, `dashboard_render.py` stopped with `ModuleNotFoundError`.
2. Corrected the repository address in the README and all three versions of the paper.
3. Separated the Power BI dashboard from the web dashboard in the README, corrected the GitHub Pages address, and labelled the GIF as a Python re-rendering.
4. Added the missing HTML page header to `index.html`, so it fits phone screens. Data and calculations are unchanged.
5. Added page margins to `paper/paper.css`, so a rebuilt PDF keeps its margins.
6. Added data licence and privacy notes, and three `.gitignore` entries.

The Power BI file, workbook, figures, analysis scripts and LICENSE are byte-for-byte unchanged.

## Not tested

- Opening, displaying or refreshing the `.pbix` file in Power BI Desktop. Its contents were read by software only.
- Windows, macOS and Python versions other than 3.13.
- `paper/build_paper.sh` exactly as written, because it downloads Playwright 1.48.2. The same steps were run with a newer Chrome: 14 pages, with a few line breaks in different places. The older version may leave out page numbers.
- The live GitHub Pages site.
- External links and reference DOIs.

## Known limitations

- The Power BI file stores a Windows download path that includes a user name. To refresh the data, change the path under **Data source settings**.
- The paper says HER2 status was not in the models, which is correct. However, the dataset does hold `HER2_SNP6`, `THREEGENE` and the Nottingham Prognostic Index (`NPI`). The Future work section, which suggests adding HER2 status from the full release, could say so.
- The proportional hazards assumption was not tested, as the paper states.
