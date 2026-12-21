# Model Card: CLIPedia SOM (240805)

**Model:** CLIPedia Self-Organizing Maps  
**Date:** 2024-08-05

## Description
SOM models trained on CLIP-encoded Wikipedia embeddings.

## Files
- `globalSom.wxf` — global SOM
- `localSoms_0-512.wxf` — local SOMs, part 1
- `localSoms_513-1024.wxf` — local SOMs, part 2

## Training
- **Data:** Wikipedia dump (Apr 2024)
- **Framework:** Mathematica 13.2 + RTX 3080 Ti
- **Iterations:** Trained for 32, iteration 17 picked (QE still decreasing, TE still low)
- **Neighborhood:** exponential decay
- **Selected kernel:** exported as `240813_i17_I.wxf` (13 Aug 2024)