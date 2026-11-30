# Leaf pigment responses to *Leptocybe invasa* oviposition in *Eucalyptus* clones

Data and R code for the article:

> *Contrasting leaf pigment responses to Leptocybe invasa oviposition in resistant and susceptible Eucalyptus hybrid clones.* [Authors]. [Journal], [year]. DOI: [article DOI]

Chlorophyll a, chlorophyll b, carotenoids and anthocyanins were quantified in leaves of two *E. tereticornis* × *E. camaldulensis* clones (VS058, susceptible; VS062, resistant), uninfested or infested by *L. invasa*, at 15 and 96 h after infestation. A preliminary assay tested the repeatability of the extraction protocol.

## Contents

| Path | Description |
| --- | --- |
| `data/raw/pos-adaptacao.txt` | Main experiment: pigment contents per plant (n = 5 per clone × treatment × time) |
| `data/raw/100mg_1,5ml.txt` | Protocol assay: 100 mg tissue in 1.5 mL buffer |
| `data/raw/200mg_2ml.txt` | Protocol assay: 200 mg tissue in 2 mL buffer |
| `data/data_dictionary.csv` | Description of every column and coded value |
| `analysis/analise_pigmentos.Rmd` | Complete analysis: models, contrasts, tables and figures |
| `analysis/analise_pigmentos.html` | Rendered report with all outputs |
| `output/tables/` | Tables 1, 2 and S1–S3 (CSV) |
| `output/figures/` | Figures 2, 3, S1 and S2 (TIFF, 600 dpi) |
| `output/supplementary/` | Supplementary Tables S1–S3 formatted for the journal (XLSX) |

## Units

Pigment contents are **relative units**: they were calculated with the equations of Sims and Gamon (2002) from microplate absorbances without path-length correction. Values are comparable among treatments, which were all read under identical conditions, but not among pigments or with absolute concentrations reported elsewhere.

## Reproducing the analysis

Requires R ≥ 4.5 and the packages `car`, `emmeans`, `ggplot2`, `ragg`, `rmarkdown` and `openxlsx`.

```r
install.packages(c("car", "emmeans", "ggplot2", "ragg", "rmarkdown", "openxlsx"))
rmarkdown::render("analysis/analise_pigmentos.Rmd")
```

All outputs are written to `output/`. Raw data files are read as provided and never modified. Versions used for the article are listed at the end of the rendered report (`sessionInfo()`).

## License

Code: MIT (see `LICENSE`). Data: CC BY 4.0 (see `data/LICENSE`).

## Citation

See `CITATION.cff`, or cite the archived version: [Zenodo DOI].
