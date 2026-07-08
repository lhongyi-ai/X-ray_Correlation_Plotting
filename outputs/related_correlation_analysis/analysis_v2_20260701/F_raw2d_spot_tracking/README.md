# Phase F — definitive static test: raw-2D spot-centroid tracking

**The correct way to decide "is a peak static".** Azimuthal integration (1D)
averages out or fragments the sharp single-crystal SPOTS where a static peak
lives, so it can only say "no static ring" (Phase E). In the raw 2D image each
spot is a compact blob at a well-defined (2θ, χ); its 2θ centroid is clean. A
crystallite keeps its χ as pressure changes (orientation fixed), so we track
spots by (χ ~fixed, 2θ within motion tolerance) across the **static (0deg)
series** and judge each spot's 2θ-vs-P slope:

- slope ≈ 0 (CI excludes real motion) → **STATIC**
- slope significantly > 0 → **MOVING** (sample crystallite compressing)
- < 4 frames or < 3 GPa span → **UNDETERMINED**

Guards: spots adjacent to masked bins are rejected (a module-gap edge sits at a
fixed detector position and would otherwise fake a static peak); spots must be
χ-localized (FWHM < 18°) to be single-crystal, not ring.

## Result

| cell | STATIC | MOVING | UNDETERMINED | tracks ≥4 frames |
|---|---|---|---|---|
| Cell_29 | **1** | 37 | 944 | 47 |
| Cell_14 | 0 | 0 | 417 | 0 |

- **Cell_29 has exactly one confirmed static peak: 2θ = 19.271°, d = 1.2346 Å,
  χ = 131.8°.** Tracked over 6 static frames spanning 7.5 GPa, 2θ span 0.0025°,
  slope −0.0002 ± 0.0002 °/GPa (statistically zero). Not adjacent to a gap, not
  matching a diamond/Ne/Re reference line → a genuinely fixed spot of
  unidentified origin (gasket grain / instrument / high-order anvil reflection).
  See `Cell_29_spot_2theta_vs_pressure.png`: it is the flat blue line while all
  sample spots rise.
- **37 moving spots** = sample crystallites (2θ rises with P).
- **944 undetermined** = intermittent spots seen in <4 frames (appear/disappear
  as orientation shifts slightly) — cannot be judged.
- **Cell_14: nothing decidable** — only 2 static exposures (0.7, 1.3 GPa), no
  pressure lever arm. To determine static peaks in Cell_14 you would need more
  static (0deg) exposures across its pressure range.

## Bottom line

The honest answer to "is peak X static": on this dataset, **exactly one peak is
positively confirmed static (Cell_29, 19.27°)**; the sample peaks are moving; the
vast majority of spots are intermittent and undetermined. A truly complete
census would need static exposures at every pressure for both cells.
