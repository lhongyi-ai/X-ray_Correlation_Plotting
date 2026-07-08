# Curation Manifest

Prepared on 2026-07-08 from `/Users/stanley/x-ray`.

## User Request

Collect all correlation-related scripts, algorithms, results, and related
content, especially:

1. latest per-peak maps, including area and location;
2. window-to-window across frames;
3. window-to-window inside the same frame;
4. no earlier automated ring filtering content.

## Included Core Output Trees

| Path | Reason |
| --- | --- |
| `outputs/correlation_suite_20260621_high_recall_scored_v2/01_per_peak_frame_correlation/` | Latest high-recall scored per-peak frame-correlation outputs. Includes area maps and location/position maps. |
| `outputs/correlation_suite_20260621_high_recall_scored_v2/02_same_window_acf_across_frames/` | Same-window ACF/Pearson maps across frames, plus NCC/shift maps. |
| `outputs/correlation_suite_20260621_high_recall_scored_v2/03_single_frame_window_acf/` | Window-to-window ACF maps inside each individual frame. |
| `outputs/correlation_suite_20260621_high_recall_scored_v2/02_same_window_acf_across_frames_nonoverlap/` | Non-overlap control for across-frame window maps. |
| `outputs/correlation_suite_20260621_high_recall_scored_v2/03_single_frame_window_acf_nonoverlap/` | Non-overlap control for same-frame window maps. |
| `outputs/xdi_pressure_window_maps_20260703/` | Later pressure-window interpretation layer with cross-pressure and within-frame window correlation products. |

## Included Related Output Trees

| Path | Reason |
| --- | --- |
| `outputs/related_correlation_analysis/analysis_v2_20260701/D_percell_correlation/` | Corrected per-cell correlation audit. |
| `outputs/related_correlation_analysis/analysis_v2_20260701/G_merged_correlation/` | Explains why raw frame-correlation should not be used to merge cells and records the merged-analysis conclusion. |
| `outputs/related_correlation_analysis/analysis_v2_20260701/H_window_metrics/` | Focused window metric output related to the window-correlation work. |
| `outputs/related_correlation_analysis/analysis_v2_20260701/F_raw2d_spot_tracking/` | Raw-2D static/moving evidence consumed by later pressure-window interpretation. |
| `outputs/related_correlation_analysis/peak_trajectories_20260701/` | Peak-trajectory tracking results related to static/moving peak interpretation. |
| `outputs/related_correlation_analysis/final_interpretable_xrd_20260703/` | Final synthesis layer, including the correlation diagnostic appendix. |

## Included Scripts

Core reproduction and plotting scripts:

- `scripts/compare_integrated_peaks.py`
- `scripts/per_peak_correlation_maps.py`
- `scripts/window_autocorrelation_correlations.py`
- `scripts/run_correlation_suite.py`
- `scripts/xdi_pressure_window_maps.py`

Dashboard/comparison/validation scripts:

- `scripts/xrd_results_dashboard.py`
- `scripts/compare_peak_suite_outputs.py`
- `scripts/static_peak_and_overall_correlation.py`
- `scripts/scientific_peak_group_validation.py`
- `scripts/candidate_event_validation.py`

Related analysis scripts and imported helpers:

- `scripts/peak_trajectory_tracking.py`
- `scripts/d_percell_correlation.py`
- `scripts/g_merged_correlation.py`
- `scripts/h_window_metrics.py`
- `scripts/final_interpretable_xrd_package.py`
- `scripts/xrd_geometry.py`
- `scripts/b_static_diamond_2d.py`
- `scripts/f_raw2d_spot_tracking.py`
- `scripts/e_static_determination.py`

## Explicitly Excluded

Automated ring filtering work is out of scope and was not copied:

- `outputs/auto_ring_filter_batch_poni_microz4p2_ringw3/`
- `outputs/auto_ring_filter_batch_radius_groups_cell29_10deg_by_pressure_legend_outside/`
- `scripts/auto_spot_ring_filter.py`
- `scripts/batch_auto_spot_ring_filter.py`

Also excluded:

- `Data/`
- `raw_data/`
- `raw_data.zip`
- `GSAS-II-build/`
- notebooks and local cache directories.

## Notes

- The committed outputs are current generated artifacts, not only scripts.
- The raw inputs are deliberately absent, so reruns require restoring the local
  integrated `.xy` folders.
- Some related outputs record later conclusions that the original frame-level
  correlation metrics are diagnostic rather than definitive for this dataset.
