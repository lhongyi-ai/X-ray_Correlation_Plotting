# Candidate Event Validation Report

## 1. Executive summary

This report turns the XDI-inspired maps into reviewable candidate events. The maps are used as a navigation layer: they point to pressure/window regions that deserve inspection. They do not prove phase identity by themselves.

- Input XDI suite: `outputs/xdi_pressure_window_maps_20260703`
- Input peak-group suite: `outputs/correlation_suite_20260621_high_recall_scored_v2`
- Candidate events selected: 18
- High-priority manual checks: 13
- Wavelength used for d/q: 0.41330 A

![Candidate event overview](figures/candidate_event_overview.png)

## 2. Input suite and methodology

Each integrated `.xy` scan is treated as an I(2theta) curve. Each sliding 2theta window is treated as an ROI. Existing ROI, Tier A/B/C counts, NCC/shift, ACF, FWHM, and static-score columns are read from the completed XDI suite. The peak detector was not changed. Candidate events were then selected from multiple categories so the catalog is not biased toward only the strongest peaks.

## 3. Pressure ordering

- Cell_14: 0.7 GPa, 1.3 GPa, 6.6 GPa, 10.4 GPa, 13.3 GPa, 15.6 GPa

- Cell_29: 1 GPa, 1.5 GPa, 2.3 GPa, 3.9 GPa, 5 GPa, 6.2 GPa, 7.4 GPa, 8.5 GPa, 9.8 GPa, 12.8 GPa

Decompression scans are not part of the pressure-window maps, but decompression detections in the peak-group table are used for the hysteresis candidate.

## 4. Candidate event categories

- likely_static_background_diamond_like_peak: 3

- Tier-B-dependent weak trajectory: 2

- systematic_2theta_shift: 2

- NCC_drop_or_window_structural_change: 2

- recurring_pressure_dependent_peak_group: 2

- isolated_strong_peak: 1

- compression_decompression_hysteresis: 1

- sudden_appearance_with_pressure: 1

- disappearance_with_pressure: 1

- FWHM_or_broadening_anomaly: 1

- ROI_area_anomaly: 1

- high_ACF_similarity_pattern_repeated_across_windows: 1

## 5. Top sample-like pressure-dependent candidates

- event_002: possible_sample_candidate; nearest UOTe (0, 0, 2); notes: nearest reference is 1.3963 deg away; 2D ring/spot class nearest 4.7666 deg: isolated/sparse

- event_005: possible_sample_candidate; nearest UOTe (1, 0, 5); notes: nearest reference is 0.0233 deg away; raw2D spot tracking nearest 17.3983 deg: UNDETERMINED, n=1, span=0.0; 2D ring/spot class nearest 17.4040 deg: sample (moving); existing d/EOS table nearest trajectory 31: irregular, ref=nan nan

- event_006: possible_sample_candidate; nearest W (1, 0, 1); notes: nearest reference is 0.1416 deg away; raw2D spot tracking nearest 10.7516 deg: UNDETERMINED, n=1, span=0.0; 2D ring/spot class nearest 10.7287 deg: sample? (irregular motion); existing d/EOS table nearest trajectory 6: irregular, ref=Re-gasket(ambient) (0, 0, 2)

- event_007: possible_sample_candidate; nearest UOTe (1, 0, 2); notes: nearest reference is 0.0003 deg away; raw2D spot tracking nearest 9.3073 deg: UNDETERMINED, n=1, span=0.0; 2D ring/spot class nearest 9.2974 deg: isolated/sparse; existing d/EOS table nearest trajectory 12: FLAT, ref=nan nan

![Top shifting events](figures/top_shifting_events.png)

## 6. Appearing/disappearing features

- event_007: sudden_appearance_with_pressure, Cell_14, 9.313 deg. Tier A+B count/ROI increases across the pressure series (delta count=5.0, delta ROI=72.93).

- event_008: disappearance_with_pressure, Cell_14, 9.979 deg. Tier A+B count/ROI decreases across the pressure series (delta count=-6.0, delta ROI=68.64).

![Appearing/disappearing events](figures/top_appearing_disappearing_events.png)

## 7. Systematically shifting features

- event_005: Cell_29, 2theta~17.389 deg, shift span 0.949 deg.

- event_006: Cell_29, 2theta~10.747 deg, shift span 0.743 deg.

- event_017: Cell_14, 2theta~14.131 deg, shift span 0.032 deg.

- event_018: Cell_14, 2theta~23.670 deg, shift span 0.019 deg.

## 8. FWHM / broadening anomalies

- event_009: FWHM change 11.5261 deg; check if this is true broadening or overlap/background.

## 9. NCC/ACF window-level structural changes

- event_011: median prev NCC=0.507; min zero-shift prev NCC=-0.567; median |shift|=0.220 deg median ACF change=0.507

- event_012: median prev NCC=0.483; min zero-shift prev NCC=-0.436; median |shift|=0.220 deg median ACF change=0.441

- event_013: median prev NCC=0.983; min zero-shift prev NCC=-0.135; median |shift|=0.020 deg non-overlap ACF similarity=0.996; paired windows=2.50-3.50 and 8.50-9.50

![Pressure-window event map](figures/pressure_window_event_map.png)

## 10. Tier-B-dependent weak signals

- event_001: group(s) 36, 2theta~3.387 deg; needs manual confirmation.

- event_002: group(s) 75, 2theta~4.679 deg; needs manual confirmation.

![Tier-B weak events](figures/tier_b_dependent_weak_events.png)

## 11. Likely static/background/diamond/gasket candidates

- event_001: possible_background; nearest UOTe (0, 0, 2); raw-2D evidence: none

- event_004: possible_background; nearest Ruby (1, 0, 4); raw-2D evidence: raw2D spot tracking nearest 9.3728 deg: UNDETERMINED, n=2, span=0.0237; 2D ring/spot class nearest 9.3675 deg: sample? (irregular motion)

- event_008: possible_background; nearest Ruby (2, -1, 0); raw-2D evidence: raw2D spot tracking nearest 9.9812 deg: UNDETERMINED, n=1, span=0.0; 2D ring/spot class nearest 10.0372 deg: sample? (irregular motion)

- event_009: likely_gasket_or_medium; nearest W (1, 0, 3); raw-2D evidence: raw2D spot tracking nearest 11.6886 deg: UNDETERMINED, n=1, span=0.0; 2D ring/spot class nearest 11.5316 deg: textured static arc

- event_014: likely_static_background; nearest W (1, 1, 2); raw-2D evidence: raw2D spot tracking nearest 19.2713 deg: STATIC, n=6, span=0.0025; 2D ring/spot class nearest 19.1970 deg: isolated/sparse

- event_015: possible_background; nearest UOTe (2, 1, 3); raw-2D evidence: raw2D spot tracking nearest 19.0709 deg: UNDETERMINED, n=1, span=0.0; 2D ring/spot class nearest 19.0757 deg: isolated/sparse

- event_016: possible_background; nearest UOTe (0, 0, 6); raw-2D evidence: raw2D spot tracking nearest 18.6652 deg: UNDETERMINED, n=1, span=0.0; 2D ring/spot class nearest 18.7054 deg: sample (moving)

Static rule used here: high zero-shift NCC, small best shift, small pressure slope, persistent signal, then raw-2D centroid confirmation. Correlation can nominate a peak/window; raw 2D is the authority before masking.

Strict all-compression-frame 1D peak-group candidates found: 15. Raw-2D confirmed static spots found: 1.

- raw2d_confirmed_static_spot: Cell_29, 2theta~19.2713 deg, notes: This is the authoritative static evidence; use it as mask-candidate proof before masking.

- strict_peak_group_all_compression_frames: Cell_14, 2theta~4.8953 deg, notes: Strict all-frame 1D peak-group candidate; requires raw-2D confirmation.

- strict_peak_group_all_compression_frames: Cell_14, 2theta~5.3301 deg, notes: Strict all-frame 1D peak-group candidate; requires raw-2D confirmation.

- strict_peak_group_all_compression_frames: Cell_14, 2theta~14.1367 deg, notes: Strict all-frame 1D peak-group candidate; requires raw-2D confirmation.

- strict_peak_group_all_compression_frames: Cell_14, 2theta~14.2209 deg, notes: Strict all-frame 1D peak-group candidate; requires raw-2D confirmation.

- strict_peak_group_all_compression_frames: Cell_14, 2theta~21.7584 deg, notes: Strict all-frame 1D peak-group candidate; requires raw-2D confirmation.

- strict_peak_group_all_compression_frames: Cell_14, 2theta~22.2352 deg, notes: Strict all-frame 1D peak-group candidate; requires raw-2D confirmation.

- strict_peak_group_all_compression_frames: Cell_14, 2theta~22.7471 deg, notes: Strict all-frame 1D peak-group candidate; requires raw-2D confirmation.

- strict_peak_group_all_compression_frames: Cell_14, 2theta~22.8593 deg, notes: Strict all-frame 1D peak-group candidate; requires raw-2D confirmation.

- strict_peak_group_all_compression_frames: Cell_14, 2theta~23.6025 deg, notes: Strict all-frame 1D peak-group candidate; requires raw-2D confirmation.

- strict_peak_group_all_compression_frames: Cell_14, 2theta~23.6797 deg, notes: Strict all-frame 1D peak-group candidate; requires raw-2D confirmation.

- strict_peak_group_all_compression_frames: Cell_29, 2theta~2.3486 deg, notes: Strict all-frame 1D peak-group candidate; requires raw-2D confirmation.

![Static/background events](figures/likely_static_background_events.png)

## 12. Reference assignment results

- unresolved: 7

- possible_background: 5

- possible_sample_candidate: 4

- likely_gasket_or_medium: 1

- likely_static_background: 1

Assignments are intentionally cautious. A nearby reference line is not enough; pressure behavior and raw 2D evidence must agree.

## 13. Raw 2D validation status

High-priority events in raw-image review index: 13; matched raw TIFF paths: 13.

![Manual review contact sheet](figures/manual_review_contact_sheet.png)

## 14. Co-varying peak-group clusters

- cluster_011: size 59, Cell_14 | 01-16GPa | flat | fwhm_stable | TierA_present. Candidate correlated set only.

- cluster_040: size 39, Cell_29 | 01-13GPa | flat | fwhm_stable | TierA_present. Candidate correlated set only.

- cluster_039: size 37, Cell_29 | 01-13GPa | flat | broadens | TierA_present. Candidate correlated set only.

- cluster_013: size 30, Cell_14 | 01-16GPa | flat | narrows | TierA_present. Candidate correlated set only.

- cluster_042: size 28, Cell_29 | 01-13GPa | flat | narrows | TierA_present. Candidate correlated set only.

- cluster_010: size 26, Cell_14 | 01-16GPa | flat | broadens | TierA_present. Candidate correlated set only.

- cluster_038: size 24, Cell_29 | 01-10GPa | flat | narrows | TierA_present. Candidate correlated set only.

- cluster_055: size 21, Cell_29 | 02-13GPa | flat | fwhm_stable | TierA_present. Candidate correlated set only.

![Co-varying clusters](figures/co_varying_peak_group_clusters.png)

## 15. Recommended manual checks

- event_001: inspect local .xy, raw 2D at `2.3GPa`, and nearest reference/refinement lines.

- event_002: inspect local .xy, raw 2D at `1.5GPa`, and nearest reference/refinement lines.

- event_003: inspect local .xy, raw 2D at `5GPa`, and nearest reference/refinement lines.

- event_004: inspect local .xy, raw 2D at `1GPa`, and nearest reference/refinement lines.

- event_005: inspect local .xy, raw 2D at `6.2GPa`, and nearest reference/refinement lines.

- event_006: inspect local .xy, raw 2D at `3.9GPa`, and nearest reference/refinement lines.

- event_007: inspect local .xy, raw 2D at `15.6GPa`, and nearest reference/refinement lines.

- event_008: inspect local .xy, raw 2D at `15.6GPa`, and nearest reference/refinement lines.

- event_011: inspect local .xy, raw 2D at `15.6GPa`, and nearest reference/refinement lines.

- event_012: inspect local .xy, raw 2D at `9.8GPa`, and nearest reference/refinement lines.

## 16. Main limitations

- Integrated 1D curves can merge sample, diamond, gasket, pressure-medium, and detector features.

- A single event is weaker than a co-varying set of peaks or a refinement/EOS trend.

- Cell_14 static-spot classification remains underpowered compared with Cell_29.

## 17. Suggested next scientific actions

- Manually review the high-priority event folders first, especially local XY plots and raw TIFF contact sheets.

- Promote only events with consistent local XY, raw-2D, and reference/refinement behavior into the paper narrative.

- Use confirmed static/background candidates as mask candidates, then rerun physical XRD analysis only after raw-2D confirmation.

## Event evidence snapshots

### event_001: Tier-B-dependent weak trajectory

![event_001 local XY](events/event_001/local_xy_pressure_series.png)

### event_002: Tier-B-dependent weak trajectory

![event_002 local XY](events/event_002/local_xy_pressure_series.png)

### event_003: isolated_strong_peak

![event_003 local XY](events/event_003/local_xy_pressure_series.png)

### event_004: compression_decompression_hysteresis

![event_004 local XY](events/event_004/local_xy_pressure_series.png)

### event_005: systematic_2theta_shift

![event_005 local XY](events/event_005/local_xy_pressure_series.png)

### event_006: systematic_2theta_shift

![event_006 local XY](events/event_006/local_xy_pressure_series.png)

### event_007: sudden_appearance_with_pressure

![event_007 local XY](events/event_007/local_xy_pressure_series.png)

### event_008: disappearance_with_pressure

![event_008 local XY](events/event_008/local_xy_pressure_series.png)
