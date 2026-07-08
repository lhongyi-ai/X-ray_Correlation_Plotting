# XDI-Inspired Pressure-Window Maps

This folder contains an XDI-inspired feature-mapping workflow for the pressure
series XRD data. The Hrubiak/Smith/Shen SXDM-XDI paper treats each spatial
pixel as a diffraction pattern and maps physically meaningful functionals. Here
the spatial axis is replaced by pressure, and each sliding 2theta window is an
ROI.

## What Was Computed

- Integrated scans processed: 16
- Pressure coverage: Cell_14: 0.7-15.6 GPa, Cell_29: 1.0-12.8 GPa
- Window width: 1.00 deg
- Window step: 0.50 deg
- NCC shift bound: +/- 0.35 deg
- Peak detector status: existing Tier A/B/C tables were read as-is; detector
  thresholds were not tuned or rerun.

## Main Outputs

- `tables/pressure_window_feature_table.csv`: one row per pressure x window.
- `heatmap_index.csv`: pressure x window heatmaps for area, peak density, NCC,
  shift, ACF change, FWHM, and static/background score.
- `same_window_cross_pressure_index.csv`: pressure x pressure zero-shift NCC,
  best-shift NCC, and best-shift matrices for every same 2theta window.
- `within_frame_acf_index.csv`: window x window ACF maps for every pressure,
  including all-window and non-overlapping-window versions.
- `tables/static_background_window_candidates.csv`: correlation-based
  static/background candidates.
- `tables/windows_to_check_in_raw2d.csv`: windows that deserve raw detector
  inspection.

## Important Interpretation

The static/background score is a triage score, not a final proof. A window gets
a high score when it has signal, high zero-shift correlation, small bounded NCC
shift, stable dominant/local position, and persistent peaks. That can find
candidate static regions, but true static peak calls still require raw-2D spot
centroid tracking because 1D integration mixes sample spots, diamond/gasket
spots, texture, and overlapping reflections.
