# Audit of suite folders 01–04 + the correct MERGED analysis

## Are 01–04 correct / do they make sense?

**No — not trustworthy** (not from code bugs, but from inappropriate metrics):

- **02, 03, 04 (window-ACF Pearson):** the similarity is the Pearson correlation
  of each 5° window's **autocorrelation "fingerprint".** The ACF is
  **translation-invariant**, so it discards *where* the peaks are — exactly the
  information that distinguishes phases/pressures. Proven with controls:
  - two random-noise windows → ACF-Pearson ≈ **0.00** (floor works for noise),
  - two windows each with ONE peak at **different** positions/widths → **0.92**,
  - non-overlapping windows of the **same** frame (totally different 2θ) → **0.66**.
  So whenever peaks exist the score sits in ~0.6–0.9. The reported
  within-cell 0.79 / cross-cell 0.70 / unrelated 0.66 are **all inside this
  floor** → no real discrimination. The ±1° "best shift" further inflates 02.
- **01 (per-peak ROI-area agreement):** metric = 1 − |area_i − area_j|/max. It's
  intensity-based (not reproducible for spotty single-crystal-like data) and runs
  on **~625 over-detected peak groups** (real peaks ≈ 10–20/frame). Mostly noise.

## Should Cell_14 and Cell_29 be merged? YES — but not via pattern correlation

You are right that both are the same UOTe material. Evidence and the correct way:

- **Raw peak positions differ between cells even at the same pressure**
  (Cell_14 0.7 GPa vs Cell_29 1.0 GPa share only ~2 of ~13 peaks; offsets are
  scattered −0.5…+1.6°, *not* a calibration shift). So *any* frame-vs-frame
  correlation (intensity, ACF, or position) is low cross-cell — a **data
  property** (spotty texture → each cell samples different reflections), not a
  metric bug. Merging by correlating raw patterns cannot work.
- **`UOTe-calc_reflections.txt` is an idealized tetragonal P4 cell (a=4.3,
  c=9.2)** that does NOT match the real data (neither cell indexes to it above a
  random baseline). Don't use it as the reference.
- **The refinements (`Data/Cell_*_refin*`, Jana/GSAS) are authoritative.** Both
  cells refine to the **same multi-phase model: Pnmm (#59) + R3c (#161) + cubic**,
  with Im-3m/Fm-3m appearing by ~6 GPa (**pressure-induced phase transitions**).
- **Using the refined model, both cells fall on ONE consistent compression
  curve** (`merged_refined_EOS.png`, `merged_refined_EOS_Pnmm.csv`): primary
  Pnmm volume 0.7 GPa→91.0, 1.0→89.0, 1.3→86.2, 1.5→84.8 … 12.8→77.7 Å³.
  Cell_14's points slot into Cell_29's trend → **same material, merge valid**.
  a and b converge near ~8.5 GPa (orthorhombic → higher symmetry).

## Bottom line for "ensure the correlation is correct first"

The frame-correlation approach (01–05) is the wrong tool for this dataset: the
sample is **spotty (texture) and multi-phase**, so a single frame-vs-frame number
can neither be reproducible nor capture phase transitions. The correct merged
product is the **phase-resolved refinement → V(P)/EOS + phase fractions**, which
already exists in the Jana/GSAS folders and is consistent across both cells.
Static-peak determination should be done **within this phase framework** (which
peak belongs to which phase / medium / gasket), not on the raw correlation maps.
