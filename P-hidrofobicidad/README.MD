# Hydropathy Profile of the SIRT1 Protein

A small R tool that computes and plots the Kyte-Doolittle hydropathy profile of a protein
sequence, and reports which windows are the most hydrophilic. Run on the human SIRT1 sequence
(747 residues).

## What it does

Hydropathy profiling is a standard first look at a protein sequence: averaging a residue
hydropathy scale over a sliding window smooths out single-residue noise and shows which stretches
are hydrophobic and which are hydrophilic. Hydrophilic stretches tend to sit on the surface of a
folded protein, which is the usual starting point when choosing where to place a tag or where a
loop may be.

The script takes a sequence as a string and returns three things:

1. **A quality check.** It strips whitespace, upper-cases the sequence, and reports what percentage
   of characters are not one of the 20 standard amino acids, so an unusable input is visible before
   anything is computed rather than failing silently.
2. **A table of windows,** each with its start and end coordinate and its mean Kyte-Doolittle
   index, sorted so the most hydrophilic windows can be read off the top. The script prints the
   three most hydrophilic windows.
3. **A plot** of the profile along the sequence, coloured on a continuous blue-to-red scale with a
   dashed line at zero.

The window size is a parameter (default 7), so the same sequence can be looked at with a shorter
window for local detail or a longer one for broader trends.

## What it does not do

This is a sequence-level calculation, not a structural prediction. It does not predict
thermodynamic stability, transmembrane topology, or 3D structure, and the hydrophilic windows it
reports are a starting point for inspection rather than validated sites. For those, the profile
would need to be checked against a structure or a dedicated predictor.

## How it works

- Hydropathy values come from the Kyte-Doolittle scale, held as a named vector so another scale
  can be passed in instead.
- Non-standard residues are set to zero so one unknown character does not break the whole calculation, and are counted in the quality check.
- The sliding mean uses `zoo::rollmean` (vectorized) rather than a loop.

## Files

| File | Contents |
|---|---|
| `proyecto_final.R` | The script, with the SIRT1 sequence as the worked example |

## Tools

R, `ggplot2` for the plot, `zoo` for the sliding window, base R for string handling.

## Running it

```r
source("proyecto_final.R")
# or, with your own sequence:
analyze_protein(sequence = "MADEAALALQ...", window_size = 7)
```
