# Estimating soil organic carbon and fertility from free Earth observation data

Version française disponible ici : [`SUMMARY_FR.md`](SUMMARY_FR.md)

**A statistical decision-support framework for soil surveys: where a prediction can be trusted, how uncertain it is, and how few field samples it needs**

Touati Saber · Ongoing doctoral research · December 2026

Laboratory soil surveys are costly. My doctoral research examines how far free satellite data can reduce the number of samples needed, and where they cannot replace them. The models estimate topsoil organic carbon (OC, 0–20 cm) and classify soils by fertility level, using 47,442 sites worldwide from the Open Soil Spectral Library (OSSL). The aim is a framework that lowers survey costs for agricultural policy and soil fertility mapping.

- **Inputs:** Sentinel-1 radar, Sentinel-2 optical imagery, topography, climate and lithology. No coordinate and no laboratory measurement is used as a predictor.
- **Design rule:** strict train–serve consistency. A new location must be described by exactly the same extraction rules as the training sites.
- **Units:** errors and interval widths are in % OC (mass of organic carbon per mass of soil).

## Main result: what 30 field samples can achieve

A model trained without any African data was applied to 925 sites in sub-Saharan Africa, then corrected with a few local laboratory analyses. The table gives medians over 100 random draws, always evaluated in other blocks of 50 km. Coverage is the share of laboratory values that fall inside the 90% interval.

| Local samples | Blocks of 50 km sampled | Error (RMSE) | Half-width of the 90% interval | Coverage (target: 90%) |
| --- | ---: | ---: | ---: | ---: |
| None | — | 1.436 | ±7.62 | 94.0% |
| 30 clustered | 3 | 1.303 | ±1.04 | 78.6% |
| **30 dispersed** | **20** | **1.285** | **±1.46** | **90.9%** |
| 50 dispersed | 26.5 | 1.272 | ±1.48 | 90.8% |

- **Thirty dispersed samples make the interval usable.** Its half-width falls by 81%, and its coverage stays close to the target. The calibration error of the fertility probabilities (ECE, where 0 is perfect) falls from 0.280 to 0.087–0.101, depending on the correction method.
- **Clustered samples give false confidence.** Thirty samples taken from only 3 blocks produce a narrower interval, but it contains only 78.6% of the laboratory values.
- **Beyond 30 samples, the gain is small.** Going to 50 barely reduces the error and does not narrow the interval.

For a survey planner, this means spreading a limited budget over many places before adding samples in the same place. The study does not model monetary costs: the number and placement of the samples stand in for them.

![Error, R², coverage, interval width and calibration error against the number of local samples, for clustered and dispersed sampling](figures/fig_cell7_africa_localization_curve.png)

*Figure 1. Effect of local samples in sub-Saharan Africa. Row A: clustered samples. Row B: dispersed samples. Bars show the interquartile range over the draws; the table uses the “mean shift” correction.*

## How the models are tested

Soil samples come in clusters, which makes a random split misleading: 41.3% of the test sites would have a training site within 1 km. Three stricter tests replace it.

- **Spatial cross-validation (CV).** The sites are grouped into 3,437 blocks of 50 km, and whole blocks are held out. Only 0.55% of the test sites then have a training site within 1 km. The block size was chosen with a nearest-neighbour distance diagnostic (kNNDM).
- **Regional transfer (LODO, leave-one-domain-out).** Each of four regions (Europe, the United States, Africa and Canada) is predicted by models that have never seen it.
- **Second laboratory (WOODWELL).** European LUCAS samples measured in a second laboratory are held out as an inter-laboratory check.

## What the models achieve

The reference ladder adds one data source at a time, on the same sites and the same blocks. It is now locked, and `M4` is the reference model.

| Stage | Data | RMSE (CV) | R² (CV) | RMSE (LODO) |
| --- | --- | ---: | ---: | ---: |
| `M0` | Topography and climate | 7.832 | 0.197 | 7.834 |
| `M1` | Sentinel-1 | 8.521 | 0.050 | 7.675 |
| `M2` | Sentinel-1 and topography | 8.278 | 0.103 | 7.927 |
| `M3` | Sentinel-1, topography and climate | 7.752 | 0.214 | 7.646 |
| **`M4`** | **`M3` and Sentinel-2** | **7.713** | **0.222** | **7.536** |

*Stacked ensemble with non-negative weights (NNLS), all soils. LODO is the mean of Europe, the United States and Africa; Canada has only 88 sites.*

- **A few carbon-rich soils dominate the error.** Soils above 12% OC are 8.1% of the sites but 92% of the squared error of `M4`.
- **Dedicated models predict mineral soils much better.** On soils with up to 12% OC, the RMSE is 2.217 for `M4` and 1.705 for models trained on mineral soils only. That is a ceiling, because it assumes the soil type is known. When the type must be predicted too, the gated model `2Peak-DZ-MineralSafe` reaches 1.737. Over all soils, however, it is less accurate than `M4` (8.437).
- **Fertility classes transfer better than carbon values.** `Track E1` sorts soils into poor (below 1% OC), fertile (1 to 12%) and organic (above 12%). Its ROC-AUC (0.5 is chance, 1 is perfect) is 0.899 for organic soils. For poor against fertile soils in Africa, it is 0.841 in CV and 0.808 without any African training data.

## Where a prediction can be trusted

**Area of applicability (AOA).** A dissimilarity index (DI) measures how far a site is from the training soils, and flags it beyond a threshold. In CV, the RMSE on mineral soils rises from 1.698 inside the AOA to 2.923 outside. When a region is held out, only 2.2% of the African sites and 4.3% of the US sites count as inside, so the warning works there. It is not infallible: 50.0% of the Canadian sites count as inside, although the prediction fails.

![Distance to the training soils and prediction error, inside and outside the area of applicability](figures/fig_cell7_aoa_di_diagnostics.png)

*Figure 2. Area of applicability. A: distance to the training soils. B: error on mineral soils inside (blue) and outside (orange). C: the two prediction engines compared outside the AOA. D: error against distance. The “African block” is a single 50 km cell of 16 sites whose carbon content `M4` strongly overestimates.*

**Conformal prediction intervals (WCP90).** In CV, the 90% intervals contain 89.7% of the laboratory values. Their median half-width is ±1.97% OC for the 35,552 sites that are confidently mineral and inside the AOA. Without local samples, coverage in transfer is lower: 86.8% for the second laboratory, 85.4% for Europe, 82.2% for the United States and 15.9% for Canada. Africa reaches 94.1%, but only with very wide intervals. Local calibration is designed to close this gap; so far this has been shown for Africa only.

![Coverage, quantile coverage, PIT histograms and interval width by test and soil regime](figures/fig_cell7_wcp_four_card.png)

*Figure 3. Quality of the intervals: coverage, deviation of the predicted quantiles from their targets, PIT histograms (flat is ideal), interval width and error.*

## Which model for which operational need

| Need | Model | Measured performance | Condition of use |
| --- | --- | --- | --- |
| Reference for all soils | `M4`, NNLS ensemble | RMSE 7.713, R² 0.222 (CV) | Strongly underestimates peat |
| Poor, fertile or organic soil | `Track E1` | ROC-AUC 0.899 (organic); 0.841 in CV and 0.808 in LODO (African poor or fertile) | Recalibrate the probabilities in a new region |
| Carbon content of an agricultural soil, with interval and warning | `2Peak-DZ-MineralSafe`, AOA and WCP90 | RMSE 1.737 on mineral soils (CV) | Experimental; not for organic soils |
| A region without training data | The same model with local calibration | ±1.46% OC at 90.9% coverage with 30 dispersed samples (Africa) | Spread the samples over the whole region |

## Limitations

- **Coordinate precision.** The European sites, 86% of the total, are located only to within about 1,000 m. A satellite pixel may therefore describe a neighbouring field.
- **Peat remains the bottleneck.** Only 14% of the organic soils receive a probability of 0.5 or more of being organic.
- **Sub-Saharan Africa is not Algeria.** No Algerian data has been used yet, and calcareous or arid soils may behave differently.
- **A real campaign is a single draw.** In a quarter of the draws with 30 dispersed samples, coverage is below 85%. Some samples should be kept aside to check the interval.
- **Local calibration corrects the average level, not the ranking of the sites.** After calibration, R² in Africa is still only 0.11.
- **An independent test is still needed.** The model used outside the AOA was chosen after its African results had been seen.
- **Fertility here means organic carbon.** The classes do not include nutrients, pH or texture.
- **This is not yet an operational tool.** Automatic extraction of the inputs for any given location still has to be built and tested.

## Next steps

The next phase of my doctoral research will expand the multi-sensor Earth observation layers, including longer-wavelength radar and land-cover context, and validate local field calibration in Algeria.

## Scope, disclaimer and copyright

Personal academic doctoral research conducted exclusively on open public datasets (OSSL v1.2, Copernicus Sentinel-1/2, public climate/terrain grids). Views, methods, and results are solely those of the author and do not represent official institutional positions or internal administrative data. Full code and reproducibility pipeline are maintained in a private research repository during the doctoral study.

Contains modified Copernicus Sentinel data (2017–2023). Soil data: Open Soil Spectral Library.

© 2026 Touati Saber — All rights reserved. Public overview of ongoing doctoral research; figures and text may not be reused without permission and attribution.
