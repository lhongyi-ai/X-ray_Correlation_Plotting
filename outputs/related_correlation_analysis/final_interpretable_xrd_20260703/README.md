# Interpretable High-Pressure XRD Feature Mapping

This folder is the final synthesis layer for the UOTe DAC XRD project. It
implements the decision to use correlation maps as diagnostics and to make the
paper/report about physically interpretable feature extraction: phase/refinement,
EOS, peak motion, and static artifact separation.

## Central Claim

Although simple frame-to-frame XRD correlation maps are unstable for spotty,
textured DAC data, physically constrained feature extraction reveals a consistent
high-pressure structural evolution of UOTe across two cells, including
compressing sample peaks, pressure-induced phase changes, and a small number of
static non-sample artifacts.

## Figure Set

1. `figures/01_workflow_schematic.png` - final analysis logic.
2. `figures/02_pressure_waterfall_indexed_panel.png` - pressure waterfalls with reference/index lines.
3. `figures/03_refined_eos_lattice_panel.png` - main EOS/lattice evidence.
4. `figures/04_phase_evolution_summary.png` - phase-transition narrative guide.
5. `figures/05_static_vs_moving_spot_evidence.png` - raw-2D static-vs-moving proof.
6. `figures/06_correlation_diagnostic_appendix.png` - correlation maps demoted to diagnostic evidence.

## Headline Results

- Refined Pnmm volume spans 0.7-12.8 GPa and decreases from
  90.994 to 77.708 A^3 (14.6% drop).
- Cell_14 and Cell_29 merge by refined structural/EOS trend, not by raw-pattern
  correlation.
- Cell_29 raw-2D spot tracking: 1 STATIC,
  37 MOVING, 944
  UNDETERMINED tracks.
- Cell_14 static-spot determination remains underpowered:
  0 STATIC, 0 MOVING,
  417 UNDETERMINED tracks.

## How To Regenerate

Run from the repository root:

```bash
python3 scripts/final_interpretable_xrd_package.py
```

The script only reads `outputs/analysis_v2_20260701` and writes this final
package. It does not replace the upstream analysis.
