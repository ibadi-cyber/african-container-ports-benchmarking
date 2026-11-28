# African container ports longitudinal benchmarking

Research data and Python code accompanying the study by Ibrahim Badi and Mouhamed Bayane Bouraima.

Download `African_Container_Ports_Analysis.zip`, extract it, and follow its README to reproduce the analysis. The archive contains original public source downloads with attribution, derived data, scripts, all ten comparison rules and the geographic figure.

# African container ports: reproducible analysis

Companion to “Longitudinal screening of connectivity and operational performance in African container ports” by Ibrahim Badi and Mouhamed Bayane Bouraima.

## Data and scope

The retained official downloads were accessed on 27 November 2026. Source URLs, coverage and SHA-256 hashes are in `data/provenance.json`.

- `cppi_annex.xlsx`: World Bank CPPI 2025 annex, including historical 2020–2025 scores from one release. The associated 2026 methodology uses a fixed 2024 reference distribution. Do not substitute scores from older annual reports without checking comparability.
- `data/UNCTAD_PLSCI_bulk.7z`: original UNCTAD bulk download. `data/unctad/US_PLSCI.csv` is its unchanged extracted CSV. The index scale is the global average in Q1 2023 = 100. The analysis uses 2020–2025 only.
- Both sources remain attributable to their publishers and subject to their source terms; this package does not confer a new licence over third-party data.

The available matched panel has 54 ports, 31 countries and 280 port-years. The complete panel has 40 ports, 26 countries and 240 port-years. Four quarterly PLSCI values are required per annual observation; missing values are not imputed.

## Reproduce

Python 3.12 was used. From the extracted package directory:

```bash
python -m pip install -r research/requirements.txt
python research/analyse_ports.py
python research/additional_checks.py
python research/decision_validation.py
```

Run the three scripts in that order. The second adds the final HL-specific screening variables and updates the workbook. The bootstrap uses seed 20261127 and 5,000 resamples. Rerunning regenerates derived CSVs, summary JSONs, the Excel workbook and the three figures. No network connection is required after dependencies are installed. A clean-directory rerun reproduced all generated CSVs and both statistical summary JSON files.

## Outputs

`data/African_Ports_Analysis.xlsx` contains the tables, panels, crosswalk, transitions, sensitivity classifications and final screening results. The corresponding CSVs retain full numerical precision. The workbook uses three-decimal display formatting for continuous values; all complete-panel CPPI values for 2020–2024 are integer-valued, whereas 2025 values contain decimals.

`figures/` contains the three manuscript figures at 300 dpi. `research/references.json` contains the manuscript bibliography. `data/summary.json` and `data/additional_checks.json` hold the principal checks.

## Field guide

- `C`: mean of four quarterly PLSCI values; `C_median`: their median; `P`: CPPI score. Higher is better for both indices.
- `rC`, `rP`: ascending average-rank percentiles within each year and reference sample, calculated as (rank−1)/(n−1).
- `class`: HH, HL, LH or LL at baseline thresholds of 0.5. The first letter concerns connectivity, the second operational performance. Equality belongs to H.
- `mode_years`: maximum number of years in one class; `mode` is `tie` when the modal frequency is shared.
- `n_HL`: baseline HL years out of six.
- `stability2025`: proportion of 36 specifications preserving the baseline 2025 class.
- `persistent_support`: proportion preserving at least four years in the baseline modal class. This is a general descriptive variable; it is NOT the HL-specific screen.
- `HL_support`: proportion of specifications with at least four HL years. This is the historical-support variable used in manuscript Table 3.
- `HL_years_2022_25`: number of baseline HL years during the last four years.
- `priority`: baseline 2025 HL, at least four baseline HL years, stability2025 ≥0.8, HL_support ≥0.8, and at least three HL years during 2022–2025.

The 36 specifications combine connectivity thresholds 0.4/0.5/0.6, operational thresholds 0.4/0.5/0.6, quarterly mean/median aggregation, and complete/available reference samples. Scenario agreement measures sensitivity to these choices, not a probability that a diagnosis is true.

## Matching decisions

Exact location codes are used except for Rades (CPPI TNRDS → UNCTAD TNRAD) and Toamasina (CPPI MGTOA → UNCTAD MGTMM). Matching is documented in `data/port_crosswalk.csv`. The UNECE register identifies Rades and the Tamatave/Toamasina name correspondence: https://service.unece.org/trade/locode/ . Owendo is excluded rather than assigned Libreville values. Incomplete quarterly coverage excludes Rades in 2021–2023 and Lamu in 2025. Rades is outside the complete panel; removing Toamasina preserves 230/234 remaining classifications.

## Interpretation

The final unranked shortlist is Abidjan, Cape Town, Durban, Mombasa, Pointe-Noire, Port Louis and Tema. It identifies candidates for further operational investigation, not estimates of intervention effects or investment returns. The screen is exploratory, its cut-offs are analytical choices, and the complete panel is not representative of every African port. Source revisions and differences in port definitions remain relevant limitations.

## Geographic figure added 27 November 2026

Run `python research/make_port_map.py` to regenerate `figures/africa_port_map.png` (450 dpi) and its SVG version. The map is manuscript Figure 1; the analytical figures are now Figures 2–4. `data/port_map_coordinates.csv` provides 40 complete-panel locations plus Misrata, shown separately with an orange star for the available panel. It records each coordinate source and any matching qualification. No statistical observations or calculations were changed by adding the map.

The principal coordinate source is the NGA World Port Index layer distributed by US DOE/NETL: https://arcgis.netl.doe.gov/server/rest/services/Hosted/CCS_EJ_SJ_Data/FeatureServer/17 . The retained geographic query covers −20 to 60 degrees longitude and −40 to 40 degrees latitude. Kribi is matched specifically to the deep-sea-port record, not the Kome oil terminal. Misrata uses the Misratah entry (WPI code LYMIS). Toamasina uses WPI MGTOA. Coega/Ngqura is supplemented from Wilhelmsen's port-services directory and El Dekheila from Egypt's Maritime Transport and Logistics Sector; exact links appear in the coordinate CSV. The Sokhna WPI position identifies a terminal within the port area. Positions are approximate geographic references, not terminal boundaries or navigational coordinates.

Basemap: Natural Earth, Admin 0 Countries at 1:50 million, from its maintainer's repository: https://raw.githubusercontent.com/nvkelso/natural-earth-vector/master/geojson/ne_50m_admin_0_countries.geojson . Natural Earth cartography is public domain. Basemap and regional panels use geographic longitude/latitude axes with equal plotting aspect; inset scales differ. Country boundaries follow the source depiction.

## Decision framework and retrospective evaluation

`research/decision_validation.py` reconstructs complete-history cohorts at origins 2023 and 2024 from `available_panel.csv`. Eligibility uses observations through the origin only. No future completeness filter is used. The 2025 implementation reproduces the original seven-port shortlist. With T years since 2020, required historical HL years are ceil(2T/3); recent HL years are ceil(0.75*min(4,T)). Only origins with at least four years are evaluated. Current baseline HL and both scenario-support measures >=0.800 are also required. `exclusion_reasons` records every failed condition.

The same 36 specifications are recalculated within each origin cohort (complete reference) or all available observations through that origin (available reference). The next-year target is baseline HL after ranking observed members of the origin-eligible cohort in the outcome year. The two origins each have 41 eligible ports; all 41 have a 2024 outcome, while 40 have a 2025 outcome. The one missing outcome is excluded rather than counted as failure. No selected port has a missing outcome.

Comparators are current CPPI lower-half membership and current HL membership. Equal-count controls take k ports, where k is the framework's origin-specific selection count: lowest CPPI and largest C-minus-P percentile gap among current HL ports. Ascending location code resolves ties. These controls match number of studies, not unknown study costs. Precision = selected next-year HL / evaluated selections; recall = selected next-year HL / all observed next-year HL. Pooled counts are port-origin events, not unique ports.

The framework selects Cape Town, Cotonou, Durban and Pointe-Noire in 2023; Cotonou is not HL in 2024. It selects Cape Town, Durban and Pointe-Noire in 2024, all HL in 2025. Thus there are seven selection events involving four distinct ports, six persistent target events, precision 0.857 and recall 0.261. The equal-count gap comparator has identical pooled precision; no superiority over that comparator is claimed. These selection events differ from the seven-port 2025 shortlist, whose 2026 outcomes are not evaluated.

This is exploratory retrospective evaluation within a common revised 2026 data vintage. The framework was developed on the full period; the exercise is not preregistered, independently held-out or real-time validation. Thresholds are fixed across folds, not tuned to maximize the displayed evaluation metrics. Two folds, repeated ports and shared services limit inference. The target is a relative HL classification, not observed managerial failure or realized intervention benefit.

New files:
- `data/decision_screen_all_origins.csv`: all origin-specific inputs, thresholds, support and exclusion reasons.
- `data/decision_screen_2025.csv`: complete current screening audit.
- `data/decision_validation_folds.csv`: metrics for each rule and origin.
- `data/decision_validation_summary.csv`: pooled comparison metrics (Tables 5 and 6).
- `data/decision_validation_port_predictions.csv`: selected/target status for every rule and eligible port-origin.
- Workbook sheets `Decision folds`, `Decision summary`, `Decision origins` and `Decision predictions` contain the same outputs.

Optional check: `python research/audit_decision.py`. It verifies invariance of 2023 selections after future values are destroyed, recomputes metrics from port-level predictions, confirms equal-count controls and checks the unchanged 2025 shortlist. It reruns the decision script before checking outputs.


## Ablations added 28 November 2026

The temporal comparison includes ten rules. In addition to the five annual/equal-count comparisons, it evaluates HL in the last two years; current HL plus historical recurrence; removal of both specification-support conditions; current support only; and historical support only. The recent-period condition is kept in the last three rules. Historical recurrence is ceil(2T/3), so it uses three of four years at the 2023 origin, four of five at 2024 and four of six at 2025. No future years enter selection inputs.

| Rule | Historical selections | Remain HL | Precision | Recall |
|---|---:|---:|---:|---:|
| Full screen | 7 | 6 | 0.857 | 0.261 |
| Last two years HL | 17 | 12 | 0.706 | 0.522 |
| Current HL plus historical recurrence | 14 | 11 | 0.786 | 0.478 |
| No specification support | 14 | 11 | 0.786 | 0.478 |
| Current support only | 11 | 9 | 0.818 | 0.391 |
| Historical support only | 7 | 6 | 0.857 | 0.261 |

The support conditions remove seven events, five persistent and two non-persistent. Historical support alone reproduces the full screen in these two folds. This is a selectivity trade-off, not demonstrated superiority over the strongest equal-count alternative. The next-year target is classification persistence, not independently observed need for operational intervention.

The CSV also supplies nominal Wilson intervals. For 6/7 the 95% interval is 0.487–0.974 under independent trials. Repeated ports violate that assumption: these are illustrative intervals, not calibrated panel confidence intervals.

## Source verification

The CPPI methodology note, section 5, explicitly identifies 2024 as the reference year: https://thedocs.worldbank.org/en/doc/855fe5e7123d85b05d4e84c95b8fd1e2-0400012026/original/Methodology-Note.pdf . The official annex record is https://documents.worldbank.org/en/publication/documents-reports/documentdetail/099060826180010325 .

UNECE lists TNRDS for Radès and MGTMM for Tamatave (Toamasina). TNRAD is the identifier in this UNCTAD extract; MGTOA is the identifier in the CPPI extract. The crosswalk harmonizes source identifiers by name and country and does not assert that all are current UN/LOCODEs. UNECE lists GAOWE for Owendo and GALBV for Libreville. Uncertain terminal coverage prevents treating the source series as equivalent. Primary entries: https://service.unece.org/trade/locode/tn.htm , https://service.unece.org/trade/locode/mg.htm , https://service.unece.org/trade/locode/ga.htm .

The initial 290 African CPPI observations lose six Owendo records, three Rades records and Lamu's sole observed year (2025), leaving 280. Owendo and Lamu account for the decline from 56 to 54 ports. Owendo is the sole Gabon candidate, explaining the decline from 32 to 31 countries. These filters do not remove Kenya, which retains other ports.

No comparable independent port-level outcome panel was added. UNCTAD economy-level port-call time indicators cannot be assigned to individual ports as independent validation. Selection remains a screening signal for subsequent operational diagnosis.
