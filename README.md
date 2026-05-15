# Stackband AWEI for Flood Inundation Mapping

## Overview

**Stackband AWEI** is a multi-sensor flood mapping approach that combines radar-based information from Sentinel-1 SAR imagery with optical water indices derived from Sentinel-2 imagery, particularly the **Automated Water Extraction Index (AWEI)**.
This method is designed to improve flood inundation detection in heterogeneous wetland and tropical environments where cloud cover, vegetation, and spectral confusion often reduce classification accuracy.

The framework applies a **pixel-wise feature stacking strategy**, integrating SAR backscatter and optical-derived water features into a unified dataset for machine learning–based flood classification.

---

## Background

Flood mapping using a single remote sensing source has several limitations:

* Optical imagery is highly affected by cloud cover and atmospheric conditions.
* SAR imagery can experience noise and backscatter ambiguity in urban or vegetated regions.
* Wetland environments often contain mixed pixels and complex surface characteristics.

To address these challenges, this project integrates:

* **Sentinel-1 SAR backscatter**
* **Sentinel-2 optical indices**
* **AWEI (Automated Water Extraction Index)**

into a stacked-band feature representation for more robust flood inundation analysis.

---

## What is AWEI?

The **Automated Water Extraction Index (AWEI)** is a spectral index developed to enhance water body detection while suppressing shadows and dark surfaces.

Two common formulations are:

### AWEI for Non-Shadow Areas

AWEI_{nsh}=4(Green-SWIR1)-(0.25\times NIR+2.75\times SWIR2)

### AWEI for Shadow Areas

AWEI_{sh}=Blue+2.5\times Green-1.5\times (NIR+SWIR1)-0.25\times SWIR2

Where:

* **Blue** = Sentinel-2 Band 2
* **Green** = Sentinel-2 Band 3
* **NIR** = Sentinel-2 Band 8
* **SWIR1** = Sentinel-2 Band 11
* **SWIR2** = Sentinel-2 Band 12

---

## Methodology

### 1. Data Acquisition

This framework utilizes:

| Dataset            | Purpose                                |
| ------------------ | -------------------------------------- |
| Sentinel-1 SAR     | Flood detection under cloud conditions |
| Sentinel-2 Optical | Water index extraction                 |
| DEM (optional)     | Terrain analysis and masking           |

---

### 2. Preprocessing

#### Sentinel-1

* Orbit correction
* Thermal noise removal
* Radiometric calibration
* Speckle filtering
* Terrain correction

#### Sentinel-2

* Cloud masking
* Atmospheric correction
* Band resampling

---

### 3. Feature Extraction

The following features are generated:

#### SAR Features

* VV polarization
* VH polarization
* VV/VH ratio

#### Optical Features

* NDWI
* MNDWI
* AWEI
* Spectral reflectance bands

---

### 4. Stackband Integration

All extracted features are combined into a single multi-band image using pixel-wise stacking:

```text
[VV, VH, VV/VH, NDWI, MNDWI, AWEI, B2, B3, B8, B11, B12]
```

This stacked feature space is then used as input for machine learning classification.

---

## Machine Learning Classification

The stacked dataset can be used with several classifiers, including:

* Random Forest
* Support Vector Machine (SVM)
* XGBoost
* CNN-based classification

The target classes typically include:

* Flooded area
* Non-flooded area

---

## Advantages of Stackband AWEI

* Improves flood discrimination accuracy
* Reduces cloud-cover limitations
* Enhances water detection in wetlands
* Combines spectral and structural information
* Suitable for tropical flood environments

---

## Potential Applications

* Flood inundation mapping
* Wetland monitoring
* Disaster management
* Environmental assessment
* Hydrological analysis

---

## Example Workflow

```text
Sentinel-1 + Sentinel-2
           ↓
     Preprocessing
           ↓
   Water Index Extraction
           ↓
      Stackband Fusion
           ↓
 Machine Learning Model
           ↓
   Flood Inundation Map
```

---

## Repository Structure

```text
├── data/
├── preprocessing/
├── feature_extraction/
├── modeling/
├── results/
├── notebooks/
└── README.md
```

---

## Future Development

Potential improvements for future research include:

* Temporal flood monitoring
* Deep learning segmentation
* Explainable AI integration (SHAP/LIME)
* Spatial cross-validation
* Real-time flood monitoring systems

---

## Citation

If you use this framework in your research, please cite the related publication or repository.

---

## License

This project is released under the MIT License.
