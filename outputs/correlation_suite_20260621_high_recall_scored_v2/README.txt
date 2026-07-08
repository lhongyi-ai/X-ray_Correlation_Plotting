XRD correlation suite
=====================

01_per_peak_frame_correlation:
  Two lower-triangle frame-vs-frame map sets per detected peak group:
    per_peak_heatmaps/ and per_peak_matrices/: ROI-area similarity.
    per_peak_position_heatmaps/ and per_peak_position_matrices/: peak-position similarity.

  Peak detector parameters:
    micro-prominence: 0.005
    raw-prominence: 0
    shoulder-prominence: 0
    matched-filter-prominence: 0.2
    matched-filter-widths: 2,3,5,8 samples
    min-shape-snr: 0.15
    min-shape-contrast: 0.0005
    shape-half-window: 0.16 deg
    merge-tolerance: 0.015 deg
    include-tier-c: 0

02_same_window_acf_across_frames:
  One lower-triangle frame-vs-frame ACF/Pearson map per 5 degree window.
  Handles up to +/-1 degree pressure shift by comparing neighboring windows and taking the best match.
  Also writes same-window NCC+shift maps under ncc_shift_heatmaps/ and ncc_shift_matrices/.

03_single_frame_window_acf:
  For each frame, compares all 5 degree windows within that single frame.

02_same_window_acf_across_frames_nonoverlap and 03_single_frame_window_acf_nonoverlap:
  Non-overlapping 5 degree windows starting at 3 deg, for checking overlap-driven high similarity.
