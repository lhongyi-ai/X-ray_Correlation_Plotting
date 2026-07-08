# X-ray Correlation Plotting

Curated correlation scripts and generated results from the XRD pressure-series
analysis. This repository is focused on the latest correlation plotting work:

- per-peak frame-to-frame correlation maps, including ROI area similarity and
  peak-location similarity;
- window-to-window correlation across frames/pressures;
- window-to-window correlation inside the same frame;
- later diagnostic/interpretation layers that explain which correlation outputs
  should be trusted and how they were used.

Automated ring filtering outputs and scripts are intentionally excluded.

## Main Results

- `outputs/correlation_suite_20260621_high_recall_scored_v2/`
  - `01_per_peak_frame_correlation/`: per-peak area and location maps.
    - `per_peak_heatmaps/` and `per_peak_matrices/`: ROI-area similarity.
    - `per_peak_position_heatmaps/` and `per_peak_position_matrices/`:
      peak-location similarity.
    - summary tables: `peak_table.csv`, `peak_group_table.csv`,
      `peak_group_summary.csv`, `peak_roi_area_features.csv`,
      `peak_position_features.csv`, `all_per_peak_pair_similarities.csv`,
      and `all_per_peak_position_pair_similarities.csv`.
  - `02_same_window_acf_across_frames/`: same 5 degree 2theta window compared
    across frames, including direct NCC/shift matrices.
  - `03_single_frame_window_acf/`: all windows compared against all other
    windows inside each frame.
  - `02_same_window_acf_across_frames_nonoverlap/` and
    `03_single_frame_window_acf_nonoverlap/`: non-overlap controls.

- `outputs/xdi_pressure_window_maps_20260703/`
  - later pressure-window feature maps with 1 degree windows and 0.5 degree step.
  - `cross_pressure/`: same-window cross-pressure matrices and heatmaps.
  - `within_frame_acf/`: window-by-window maps inside each pressure frame.
  - `tables/`, `matrices/`, and `heatmaps/`: interpretable feature summaries.
  - `xdi_pressure_window_report.md`: concise interpretation report.

- `outputs/related_correlation_analysis/`
  - `analysis_v2_20260701/D_percell_correlation/`: corrected per-cell
    whole-pattern correlation audit.
  - `analysis_v2_20260701/G_merged_correlation/`: audit explaining why raw
    frame-correlation is not the right merge tool across cells.
  - `analysis_v2_20260701/H_window_metrics/`: focused window metric output.
  - `analysis_v2_20260701/F_raw2d_spot_tracking/`: raw-2D evidence table used
    by later pressure-window interpretation.
  - `peak_trajectories_20260701/`: pressure-trajectory peak tracking outputs.
  - `final_interpretable_xrd_20260703/`: final synthesis and correlation
    diagnostic appendix.

## Scripts

Core scripts:

- `scripts/run_correlation_suite.py`
- `scripts/per_peak_correlation_maps.py`
- `scripts/window_autocorrelation_correlations.py`
- `scripts/xdi_pressure_window_maps.py`
- `scripts/compare_integrated_peaks.py`

Related diagnostics and synthesis:

- `scripts/d_percell_correlation.py`
- `scripts/g_merged_correlation.py`
- `scripts/h_window_metrics.py`
- `scripts/peak_trajectory_tracking.py`
- `scripts/candidate_event_validation.py`
- `scripts/scientific_peak_group_validation.py`
- `scripts/static_peak_and_overall_correlation.py`
- `scripts/final_interpretable_xrd_package.py`
- `scripts/xrd_results_dashboard.py`

Supporting utilities copied because the related scripts import them:

- `scripts/xrd_geometry.py`
- `scripts/b_static_diamond_2d.py`
- `scripts/f_raw2d_spot_tracking.py`
- `scripts/e_static_determination.py`

## Re-running

The generated results are committed here, but the raw input data are not. To
rerun the main suite, place the integrated `.xy` inputs at the expected paths
(`Data/Cell_14_integrated` and `Data/Cell_29_integrated`) and run:

```bash
python scripts/run_correlation_suite.py \
  --out-dir outputs/correlation_suite_20260621_high_recall_scored_v2
```

The Python environment used for this work is captured in `environment.yml` and
`requirements.txt`.

## Exclusions

This repository does not include:

- raw detector data or integrated input data;
- `outputs/auto_ring_filter*`;
- `scripts/auto_spot_ring_filter.py`;
- `scripts/batch_auto_spot_ring_filter.py`;
- local caches, notebooks, and environment artifacts.

See `docs/CURATION_MANIFEST.md` for the detailed inclusion/exclusion map.
