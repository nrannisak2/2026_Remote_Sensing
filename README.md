# 2026_Remote_Sensing
# Deforestation in Borneo: how much and how fast? Is it decreasing or increasing?

Course project, Remote Sensing of Earth Systems, University of Lausanne (UNIL), MSc Environmental Science.
Author: Nur Annisa Kusumawardhani. Lecturer: Prof. Gregoire Mariethoz.

This repository holds the code and data behind the report. The satellite work runs in **Google Earth Engine (JavaScript)**. The statistics, tables and figures are made in **Python**.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nrannisak2/2026_Remote_Sensing/blob/main/borneo_deforestation_python.ipynb)

## What is in the project

- **Island of Borneo:** forest loss 2001–2025 from Hansen Global Forest Change v1.13 (forest = canopy of at least 75% in 2000, all causes of loss).
- **Study area:** a 658 km² box around an oil palm plantation across the Sekonyer river from Tanjung Puting National Park, which is the reference.
- **Methods:** NDVI and NBR change, true-colour images, Random Forest (with and without a cloud class), k-means (K = 4, 6, 8), trend tests (Mann-Kendall, Theil-Sen, period comparison) and validation on 65 hand-labelled points.

## Folder structure

```
├── README.md
├── requirements.txt
├── borneo_deforestation_python.ipynb    Python notebook (Colab)
├── borneo_deforestation_python.py       same code as a plain script
├── data/                                CSV files exported from Earth Engine
├── figures/                             figures and tables made by the notebook
```

## How to run

**1. Python (Colab).** Click the Colab badge above, then add this as the first cell:

```python
!git clone https://github.com/nrannisak/2026_Remote_Sensing.git
%cd YOUR-REPO
```

Run the cells from top to bottom. Each chapter checks that its input file exists and tells you which Earth Engine script makes a missing one. Random numbers use a fixed seed (42), so the bootstrap and permutation results repeat exactly.

**2. Earth Engine (JavaScript).** Open the scripts in the [Earth Engine Code Editor](https://code.earthengine.google.com/) or use the shared link: ADD EARTH ENGINE LINK HERE. Paste a script, press Run, and use the Tasks tab to export the CSV files.

## Which script gives which file

| Earth Engine script (`gee/`) | What it does | Output |
|---|---|---|
| `borneo_overview_v1_h25.js` | Hansen loss for all of Borneo by region, year and forest type | `borneo_v2_annual_loss_by_region.csv`, `borneo_v2_forest2000_by_region.csv` |
| `borneo_definition_test_v1.js` | Forest definition test (30% and 75% canopy, primary forest, gain) | `borneo_v3_definition_test_by_region.csv` |
| `tanjung_puting_plantation_v1_1_h25.js` | Study box: plantation zone and park, yearly loss | `tp_v12_*.csv` |
| `tanjung_puting_ndvi_nbr_maps_and_validation.js` | NDVI and NBR change maps, and their comparison with Hansen loss | PNG links and text in the Console |
| `tanjung_puting_classify_v2.js` | Landsat composites and Random Forest (3 classes), validation | Console |
| `tanjung_puting_cloudclass_v2.js` | Random Forest with a fourth class, cloud (one scene per year) | Console |
| `tanjung_puting_kmeans_v2.js` | k-means for K = 4, 6, 8, checked on the 65 points | Console |

## Data

All data are open.

- Hansen et al. (2013), Global Forest Change v1.13 (`UMD/hansen/global_forest_change_2025_v1_13`).
- Landsat 5, 7, 8 and 9 Collection 2 Level 2 surface reflectance (May–October median composites, cloud mask from `QA_PIXEL`).
- GLAD primary forest mask (Turubanova et al., 2018) and JRC Global Surface Water.
- Park boundary: World Database on Protected Areas (WDPA).

The CSV files in `data/` are the tables exported from Earth Engine and used in the notebook. The 65 validation points were labelled by eye by one person; their confusion matrices are in the notebook (chapter 7).

## Requirements

Python 3.10 or newer: `numpy`, `pandas`, `scipy`, `matplotlib`, `pillow`. `rasterio` is needed only for the optional map chapter. Colab has all of these except `rasterio`.

## Main results

- Borneo lost 17.0 Mha of forest in 2001–2025 (27.3% of the forest in 2000), with a peak in 2016.
- Mean yearly loss in 2019–2025 was about 53% lower than in 2011–2016.
- No trend over 2001–2025 or 2017–2025 is significant on its own (Mann-Kendall p = 0.69 and 0.18).
- Random Forest reached 83% accuracy on the 65 points (kappa 0.72). k-means reached 65–71%.

## Limits

Validation uses only 65 points labelled by one person. Mature oil palm looks like forest in Landsat images, so the classification cannot separate them well. Loss is counted for all causes, so the report does not say why the forest was lost.

## Citation

Kusumawardhani, N. A. (2026). Deforestation in Borneo: how much and how fast? Is it decreasing or increasing? Course project report, University of Lausanne.
