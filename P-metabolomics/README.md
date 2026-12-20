# Metabolomics Normalization and Heatmap Pipeline

A proof-of-concept pipeline in Python for cleaning, filtering, normalizing and visualizing a
targeted metabolomics (LC-MS) abundance matrix as a heatmap.

> **The abundance values in this notebook are simulated.** Metabolite identities are read from the
> public study MTBLS13498 (MetaboLights); the abundance matrix for the control and treated groups
> is generated with a fixed random seed. The figure therefore demonstrates the code and the
> visualization, **not a biological result**. The pipeline is written to take a real abundance
> matrix in the same shape.

## What it does

1. **Reads the metabolite annotation table** (MAF format) and fills missing metabolite names from
   the database identifier column, so every row has a usable label.
2. **Builds the abundance matrix** for six samples (3 control, 3 treated). This is the step that is
   simulated here and that a real experiment would replace.
3. **Filters** to the 25 metabolites with the highest mean abundance, which is what makes a heatmap
   readable instead of a wall of rows.
4. **Normalizes each metabolite to its own maximum,** so every row runs from 0 to 1. This is what
   lets samples be compared across metabolites whose absolute abundances differ by orders of
   magnitude; it also means the colour shows relative, not absolute, abundance.
5. **Plots a heatmap** (viridis, labelled axes) and exports it at 300 dpi.

## Why these choices

- **Row-wise normalization** rather than column-wise: the comparison of interest is between samples
  within a metabolite, so each row is scaled on its own.
- **Viridis** rather than a rainbow palette: it is perceptually uniform and readable in greyscale
  and with colour vision deficiency.
- **Top-25 by mean abundance** as an explicit, stated cut rather than a visual one, so the filter
  is reproducible.

## Files

| File | Contents |
|---|---|
| `Perfilado.ipynb` | The pipeline, executed |
| `m_MTBLS13498_..._maf.tsv` | Metabolite annotation table from MTBLS13498 |

## Tools

Python 3, pandas, numpy, seaborn, matplotlib, Jupyter.

## Running it

```bash
pip install pandas numpy seaborn matplotlib
```

Open the notebook in Jupyter or upload it to Google Colab, with the `.tsv` file in the same folder.

## Source

Annotation data: [MTBLS13498, "Metabolic profiling reveals CAD as a central metabolic signaling
node"](https://www.ebi.ac.uk/metabolights/editor/MTBLS13498/files) (MetaboLights).
Lead authors: Pinghui Feng, Chao Qin.
