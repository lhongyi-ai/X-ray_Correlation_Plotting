# Phase D — per-cell correlation (Task 1): retire the pooled 17×17 heatmap

**What was wrong:** the suite's `05_.../overall_all_peaks_correlation_matrix.csv`
is a pooled 17×17 matrix over BOTH cells, built from a weighted composite score
(peak-presence Jaccard + ROI-area cosine + ACF medians). Two failures:
1. it mixes Cell_14 and Cell_29, which are effectively different experiments;
2. even within a cell, that composite score did not decay with pressure gap.

**Fix:** compute a simple, interpretable metric — background-subtracted
whole-pattern **Pearson correlation on a common 2θ grid** — and **never pool the
two cells**.

## Results

| cell | mean corr | corr-vs-\|ΔP\| slope | r | verdict |
|---|---|---|---|---|
| Cell_29 | 0.137 | −0.048 /GPa | −0.59 | **decays with P (physical)** |
| Cell_14 | 0.328 | −0.022 /GPa | −0.40 | decays, but weak/noisy |

- **Cross-cell mean correlation ≈ −0.005** (≈0) vs within-cell 0.18 → the two
  cells share essentially no whole-pattern similarity. Confirms: analyse each
  cell separately; the pooled matrix is dominated by ~zero cross-cell blocks.
- With the clean metric, **Cell_29 correlation decays monotonically with
  pressure gap** (0.6–0.8 at ΔP<2 GPa → ~0 by ΔP>4 GPa), i.e. the *concept* of a
  frame-correlation series is fine — the suite's composite metric was the
  problem, not correlation itself.
- **Cell_14 decays only weakly** (r=−0.40) — consistent with its static-vs-rocked
  exposure inconsistency (see `../A_rotcheck`): its high-P frames are rocked,
  low-P are static, adding non-pressure variance.

**Recommendation:** drop the pooled `overall_*` heatmaps; use these per-cell
`*_within_correlation.png` + `corr_vs_pressure_gap.png` instead.
