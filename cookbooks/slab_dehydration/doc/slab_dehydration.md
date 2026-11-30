# Subducting slab dehydration in a 2D regional model

## Goal

A 600 km x 300 km regional model with a prescribed slab, a hydrated slab
compositional field, and a dehydration reaction releasing water between 400 and
650 degrees C. The benchmark compares the model temperature profile against a
published 1D slab thermal model.

## What the benchmark asserts

| quantity | reference | tolerance |
| :--- | :--- | :--- |
| slab surface temperature at 100 km depth | 620 C | +/- 25 C |
| water release peak depth | 110 km | +/- 15 km |
| total water released over 40 Myr | 1.0 (normalised) | +/- 0.15 |

## Files

- `slab_dehydration.prm` - the model, parameters commented
- `doc/slab_dehydration.md` - this page
- `plot_profile.py` - reads the output, writes the comparison figure

## Runtime

Under 20 minutes on 8 cores at the resolution used by the cookbook.

## Why it belongs here

The existing cookbooks cover convection and subduction geometry but not the
water cycle. This adds the dehydration leg with a benchmark other groups can
reproduce, and it will be listed under contributing authors in the manual.
