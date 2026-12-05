# Spatial index of coexistence and violence escalation in Medellín

**MSc thesis in Data Science and Analytics · Universidad EAFIT · 2026** · [Full thesis (PDF, Spanish)](docs/thesis.pdf)

A two-dimensional spatial index that characterizes Medellín's micro-territories by **how intense their coexistence problems are** (X axis) and **how likely those conflicts are to escalate into serious interpersonal violence** (Y axis). It combines geospatial analytics, dimensionality reduction, regionalization and NLP on police narratives, using five years of real city records (2021–2025).

![Zone profiles](figures/map_zone_profiles.png)

## Method

| Step | What was done |
|---|---|
| Spatial unit | 3,560 **H3 hexagons** (resolution 9, ~0.11 km²), chosen by anchoring on the size of the smallest police quadrant |
| X axis: intensity | 123 emergency calls and Police Code citations aggregated per hexagon, combined with **PCA** (first component) and normalized |
| Regionalization | Contiguous hexagons merged into **291 zones** with a max-p regions approach, using separate thresholds for urban and rural areas |
| Y axis: escalation | Homicides linked to coexistence, domestic and gender-based violence, plus the **cosine similarity** between each personal-injury narrative and the centroid of homicide narratives, embedded with **BETO** (Spanish BERT); summed per zone and divided by zone size |
| Classification | Crossing the medians of both axes: **critical** (112 zones), **silent alert** (34), **high conflict with low escalation** (34) and **low intensity** (111) |
| Validation | 47 problem locations independently flagged by SISC analysts fall in critical and silent-alert zones more often than expected; sensitivity analysis over H3 resolution, regionalization thresholds, PCA components and time windows |

![X-Y scatter](figures/scatter_x_y_profiles.png)

## Honest limitations

A count-only version of the Y axis correlates strongly with the embedding-based one, so at the zone level escalation still depends mainly on the volume of injuries and homicides. The semantic reading is therefore exploratory; separating semantic signal from volume is the main line of future work.

## Repository

| Path | Content |
|---|---|
| `notebooks/01_index_pipeline.ipynb` | Full pipeline: data preparation, H3 grid, PCA, regionalization, BETO embeddings, integration and evaluation |
| `notebooks/02_sensitivity_analysis.ipynb` | Sensitivity to H3 resolution, p-max thresholds, PC2 and time window |
| `figures/` | Aggregated maps and charts produced by the notebooks |
| `docs/thesis.pdf` | Full thesis document (Spanish) |
| `data/README.md` | Description of the (non-public) input data |

**Stack:** Python · geopandas · H3 · scikit-learn (PCA, KMeans) · PyTorch · Hugging Face Transformers (BETO) · SciPy · matplotlib

> *Español:* índice espacial bidimensional de convivencia y escalada de violencia interpersonal en Medellín, con hexágonos H3, PCA, regiones max-p y embeddings BETO sobre relatos policiales. Los datos de origen no se publican porque contienen información personal.

Author: Juan David Trujillo
