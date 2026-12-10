# Conditional coverage certification for spatial window selection in Earth observation under boundary uncertainty

**A geometric and integer-optimisation methodology**

Supporting data, audit records, and reference implementation for a manuscript prepared for submission to *Earth Science Informatics*.

## Authors

Zhang Han, Wenbin Luo, Bin Ou, Dejun Mao, and Panpan Wang

**Corresponding author:** Zhang Han (han_zhang@hhu.edu.cn)

## Repository contents

This repository is organised to match the two supplementary resources cited in the manuscript.

### `Online_Resource_1/` — Supporting data and audit archive

Contains derived and supporting materials, including:

- audit records and shoreline-reference comparisons;
- historical and Sentinel-2-derived modelled geometries;
- Sentinel-2 STAC item identifiers, processing metadata, radiometric checks, and scene-selection records;
- DOTA per-image label geometries, eligibility and containment records;
- detector predictions and evaluation summaries;
- solver logs, candidate schedules, timing repetitions, and sensitivity tables;
- CSV/JSON tables and analysis, audit, and figure-generation scripts;
- selected visual-inspection segment images and interpretation records.

The archive contains derived geometries and analysis outputs. It does **not** contain the original Sentinel-2 raster assets, the original DOTA source images, or a complete raw-raster-to-water-mask processing pipeline.

### `Online_Resource_2/` — UA-RipTile reference implementation and verification

Contains:

- `reproducibility/ua_riptile_reference.py` — reference implementation of the geometry-to-optimisation stage;
- archived modelled-region geometries used by the implementation;
- six headline re-solve outputs and the software-environment record;
- five synthetic polygon-topology tests (convex, concave, polygon with a hole, disconnected multipolygon, and curved corridor).

The reference implementation starts from archived modelled-region polygons. It does not regenerate NDWI/MNDWI masks from raw Sentinel-2 imagery, infer a shoreline-error bound, or rerun DOTA detector inference.

## Reproducing the reference implementation

Requirements: Python 3.10 or later, NumPy, SciPy with the HiGHS MILP backend, and Shapely 2.x.

From the repository root:

```bash
python -m pip install numpy scipy "shapely>=2.0"
python Online_Resource_2/reproducibility/ua_riptile_reference.py \
  --package-root Online_Resource_2 \
  --synthetic-tests
```

The script re-solves the six archived headline cases, checks that the resulting window counts match the archived counts, independently verifies closed-union coverage, and runs five synthetic topology tests. Output files are written under `Online_Resource_2/reproducibility/headline_results/`.

The archived headline counts are:

| Geometry source | Dianchi | Erhai | Fuxian |
|---|---:|---:|---:|
| GSHHG | 69 | 61 | 46 |
| Sentinel-2 MNDWI | 68 | 71 | 55 |

These are results for the prescribed finite four-phase square-window candidate set and the supplied modelled regions; they are not a global optimum over arbitrary window positions, orientations, or shapes.

## Upstream data sources

The source products are not redistributed here. Retrieve them from their providers and comply with the relevant provider terms:

- **Sentinel-2 Level-2A:** item identifiers and processing metadata are recorded in `Online_Resource_1/records/sentinel2/s2_processing_metadata.json`; the manuscript identifies the Element84 Earth Search STAC API: <https://earth-search.aws.element84.com/v1>
- **GSHHG/GSHHS:** <https://www.soest.hawaii.edu/pwessel/gshhg/>
- **HydroLAKES / HydroSHEDS:** <https://www.hydrosheds.org/products/hydrolakes>
- **DOTA:** <https://captain-whu.github.io/DOTA/dataset>

Original Sentinel-2 raster assets and DOTA source images are not included. DOTA source imagery and other third-party materials remain subject to their providers' distribution terms.

## Important methodological scope

The exact optimisation guarantee applies only to the stated finite candidate set and supplied modelled region. It does not establish a deterministic shoreline-error bound, and the empirical shoreline inputs do not constitute independent surveyed shoreline truth. The 600 m target-envelope parameter is a modelling choice and has not been calibrated against a complete Sentinel-2 object-size distribution. The DOTA experiment is a transfer/geometry check, not a second hydrosphere validation.

## Citation

Please cite the associated manuscript when using these materials:

Han, Z., Luo, W., Ou, B., Mao, D., and Wang, P. *Conditional coverage certification for spatial window selection in Earth observation under boundary uncertainty: a geometric and integer-optimisation methodology*. Manuscript prepared for submission to *Earth Science Informatics*.

A persistent DOI or final bibliographic record will be added after repository archiving and publication, if applicable.

## License and reuse

No repository-wide licence has been assigned in this upload package. Before making the repository public, the authors should select and add an appropriate licence for their original code and derived materials. Third-party datasets and source imagery remain governed by their original providers' terms. The absence of a licence should not be interpreted as permission to reuse copyrighted third-party material.
