# Post-fire Lidar Dataset and 3D Reconstruction of Las Médulas World Heritage Cultural Landscape (NW Spain)

**Gabriel Navarro**<sup>1,\*</sup>, **Juan Carlos García Davalillo**<sup>2</sup>, **Juan Luis Pecharromán**<sup>3</sup>, **Antonio Tovar-Sánchez**<sup>1</sup>, **Juan Carlos Gumiel**<sup>2</sup>, **Javier Madrigal**<sup>4</sup>, **Inés Galindo**<sup>2</sup> and **Alejandro Román**<sup>1</sup>

<sup>1</sup> Institute of Marine Sciences of Andalusia (ICMAN), Spanish National Research Council (CSIC), Puerto Real, 11510, Cádiz, Spain  
<sup>2</sup> Department of Geological Risk and Climate Change, Geological and Mining Institute of Spain (CN IGME), Spanish National Research Council (CSIC), 28003 Madrid, Spain  
<sup>3</sup> Institute of History (IH), Spanish National Research Council (CSIC), 28037 Madrid, Spain  
<sup>4</sup> Instituto de Ciencias Forestales (ICIFOR-INIA), Spanish National Research Council (CSIC), 28040 Madrid, Spain  

\* Corresponding author: gabriel.navarro@csic.es

---

![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
[![DOI](https://img.shields.io/badge/DOI-10.20350%2FdigitalCSIC%2F17775-blue)](https://doi.org/10.20350/digitalCSIC/17775)
![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)
![UAV Lidar](https://img.shields.io/badge/UAV-Lidar-green?logo=drone)

---

## 📋 Abstract

Obtaining high-resolution spatial data to monitor post-fire impacts in environmentally and historically sensitive areas is essential for both heritage conservation and environmental assessment. The *Las Médulas Post-Fire lidar dataset* was acquired in September and November 2025, immediately after the wildfire that affected this UNESCO World Heritage Cultural Landscape in northwestern Spain. Las Médulas, the largest Roman gold-mining complex in the ancient world, is characterised by extensive hydraulic infrastructures and a distinctive geomorphology shaped by the *ruina montium* technique. The dataset includes UAV-based lidar point clouds and derived topographic products such as Digital Terrain Models (DTMs), Digital Surface Models (DSMs) and RGB orthomosaics, suitable for 3D reconstruction of the archaeological and natural landscape. These products document post-fire terrain conditions, vegetation loss and erosional patterns, while preserving fine-scale mining landforms. All files are openly accessible in a structured repository, providing a reproducible resource for research on cultural heritage management, ecological recovery, geomorphology and risk assessment in Mediterranean mountain environments.

---

## 📁 Repository overview

This repository contains the Python notebooks and reference geospatial data used to automate the tiling of the *Las Médulas Post-Fire lidar dataset* into standardised spatial grids. The workflow subdivides all lidar-derived layers (DTM, DSM, DOM, and LAZ point clouds) into regular tiles using GeoPandas, Rasterio and laspy, following the scheme described in the associated manuscript.

```
medulas_sd/
├── data/                                        # Reference shapefiles and tile index
│   ├── teselas_BIC_2x2km_EPSG25829.*            # 2×2 km tile grid (DTM / DSM)
│   ├── subteselas_BIC_1x1km_EPSG25829.*         # 1×1 km tile grid (DOM / LAZ)
│   ├── BIC_LasMedulas.*                         # Official BIC boundary shapefile
│   ├── teselas_BIC_2x2km_EPSG25829_info.csv     # Tile attribute table (2×2 km)
│   ├── subteselas_BIC_1x1km_EPSG25829_info.csv  # Tile attribute table (1×1 km)
│   ├── figura_3_teselas_EPSG25829.png           # Tiling scheme figure
│   └── manuscript.docx                          # Associated manuscript (in review)
└── notebooks/
    ├── 01_average_dem_by_tile.ipynb             # Average DTM rasters by 2×2 km tile
    ├── 02_average_dsm_by_tile.ipynb             # Average DSM rasters by 2×2 km tile
    ├── 03_clip_dom_orthomosaic_by_tile.ipynb    # Clip DOM orthomosaics by 1×1 km tile
    └── 04_clip_las_by_tile.ipynb               # Clip LAZ point clouds by 1×1 km tile
```

---

## 🗺️ Tiling scheme

The figure below shows the two-level tiling scheme applied to the dataset, displayed over an OpenStreetMap basemap. The black solid line delineates the official boundary of the Las Médulas Cultural Heritage Site (BIC). The **red grid** (2×2 km) was used for DTM and DSM products; the **blue grid** (1×1 km) was used for LAZ point clouds and DOM orthomosaics. Each tile is labelled with its unique identifier. All layers are in the ETRS89 / UTM Zone 29N projection (EPSG:25829).

![Tiling scheme for the Las Médulas Post-Fire lidar dataset](data/figura_3_teselas_EPSG25829.png)

---

## 📓 Notebooks

| # | Notebook | Input | Output |
|---|---|---|---|
| 01 | `01_average_dem_by_tile.ipynb` | Individual DTM rasters (0.5 m GeoTIFF) | One averaged DTM per 2×2 km tile |
| 02 | `02_average_dsm_by_tile.ipynb` | Individual DSM rasters (GeoTIFF) | One averaged DSM per 2×2 km tile |
| 03 | `03_clip_dom_orthomosaic_by_tile.ipynb` | Full RGB orthomosaic (GeoTIFF) | One clipped DOM per 1×1 km tile |
| 04 | `04_clip_las_by_tile.ipynb` | Individual LAS/LAZ point clouds | One merged LAS per 1×1 km tile |

All outputs follow the naming convention `<Product>_LasMedulas_Tile_<ID>.<ext>` and are delivered in EPSG:25829.

### ⚙️ Path configuration

Each notebook has a **Section 1 — Path configuration** cell. Before running, update the two paths marked with `<- UPDATE THIS`:

```python
# Tile shapefile (included — no changes needed)
shapefile_teselas = "../data/teselas_BIC_2x2km_EPSG25829.shp"

# Folder containing your input files  <- UPDATE THIS
carpeta_dem_individuales = r"D:\YOUR\PATH\TO\INPUT"

# Output folder  <- UPDATE THIS
carpeta_salida = r"D:\YOUR\PATH\TO\OUTPUT"
```

---

## 📦 Data availability

The full *Las Médulas Post-Fire lidar dataset* (~273 GB) is openly available at:

> Navarro, G., García-Davalillo, J.C., Pecharromán, J.L., Tovar-Sánchez, A., Gumiel, J.C., Madrigal, J., Galindo, I. & Román, A. (2025). *Post-fire UAV lidar dataset of the Las Médulas Cultural Heritage Site (León, Spain)*. DIGITAL.CSIC. [https://doi.org/10.20350/digitalCSIC/17775](https://doi.org/10.20350/digitalCSIC/17775)

The repository contains:
- 🏔️ **DTM and DSM** — GeoTIFF rasters tiled at 2×2 km (~33 GB total)
- 🛰️ **DOM orthomosaics** — RGB GeoTIFF tiled at 1×1 km (~119 GB total)
- ☁️ **LAZ point clouds** — compressed LAS tiled at 1×1 km (~121 GB total; ~15.47 billion points across 37 flights)

---

## 🛠️ Installation

### Option A — pip

```bash
pip install -r requirements.txt
```

### Option B — conda / mamba

```bash
conda env create -f environment.yml
conda activate medulas-sd
```

Then launch Jupyter:

```bash
jupyter notebook notebooks/
```

---

## 📄 Citation

If you use this code or dataset in your work, please cite:

```
Navarro, G., García Davalillo, J.C., Pecharromán, J.L., Tovar-Sánchez, A., Gumiel, J.C.,
Madrigal, J., Galindo, I. & Román, A. (2025). Post-fire lidar dataset and 3D reconstruction
of Las Médulas World Heritage Cultural Landscape (NW Spain). [Journal, under review]
```

---

## ⚖️ License

The code in this repository is released under the [MIT License](LICENSE).  
The dataset is released under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

---

## 🙏 Acknowledgements

We thank the Fundación Las Médulas for granting access and logistical support to conduct this work within the protected BIC area. This study represents a contribution to the CSIC Scientific-Technical Advisory Group for Emergency Crises (GADE-CSIC, Spain).

This research was funded by the GADE-CSIC and partially by PIE202430E238. ICMAN sensors and UAVs were funded by Spanish Government Infrastructure Project EQC2018–004275-P and SCT-OPECAM (825909). IGME sensors and UAVs were partially funded by MICIU/AEI/10.13039/501100011033/FEDER, UE in CPP2023-010560 HELICE project. A. Román was supported by the Generation D initiative, promoted by Red.es (Ministry for Digital Transformation and the Civil Service), financed by the Recovery, Transformation and Resilience Plan through the European Union's Next Generation funds.
