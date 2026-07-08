# Concise Scientific Report

## How This Adapts SXDM/XDI

SXDM-XDI maps a diffraction pattern at every spatial position and then maps
functionals such as phase, strain, or texture. This project uses the same
philosophy, but the map axes are pressure and 2theta window. Each heatmap cell
answers: "what does this local piece of the XRD pattern do at this pressure?"

That means correlation is no longer the final claim. It is a diagnostic layer
that tells us where to look for compression, phase changes, static artifacts,
or raw-2D checks.

## Pressure-Stable Regions

These are windows with high static/background score. They are stable in 1D, so
they are candidates for static/background features, but not automatically
confirmed static peaks:

| cell | window_label | static_background_score | median_ncc_zero_to_previous | median_abs_shift_to_previous | dominant_position_slope_deg_per_gpa | raw2d_static_tracks |
| --- | --- | --- | --- | --- | --- | --- |
| Cell_14 | 10.00-11.00 | 0.8193 | 0.8022 | 0.04 | 0.0003998 | 0 |
| Cell_29 | 8.00-9.00 | 0.7311 | 0.9039 | 0.02 | 0.001022 | 0 |
| Cell_29 | 3.00-4.00 | 0.7225 | 0.9436 | 0 | -0.002663 | 0 |
| Cell_29 | 9.50-10.50 | 0.6813 | 0.7475 | 0.04 | 0.006356 | 0 |
| Cell_29 | 7.50-8.50 | 0.6629 | 0.7454 | 0.02 | 0.03639 | 0 |
| Cell_14 | 9.50-10.50 | 0.6544 | 0.8118 | 0.06 | 0.005305 | 0 |
| Cell_29 | 9.00-10.00 | 0.6502 | 0.7637 | 0.04 | 0.02932 | 0 |
| Cell_29 | 11.00-12.00 | 0.6307 | 0.6648 | 0.04 | 0.008617 | 0 |
| Cell_14 | 10.50-11.50 | 0.6237 | 0.7213 | 0.04 | -0.0299 | 0 |
| Cell_29 | 4.00-5.00 | 0.6141 | 0.9596 | 0.02 | 0.007711 | 0 |

## Systematically Shifting Regions

These windows show the strongest correlation-based motion. Positive dominant
position or local-maximum slope generally means peaks move to higher 2theta
under pressure, which is the expected compression signature:

| cell | window_label | motion_score | median_abs_shift_to_reference | dominant_position_slope_deg_per_gpa | local_max_position_slope_deg_per_gpa | raw2d_moving_tracks |
| --- | --- | --- | --- | --- | --- | --- |
| Cell_29 | 17.00-18.00 | 0.775 | 0.27 | 0.04672 | 0.04672 | 1 |
| Cell_29 | 10.00-11.00 | 0.7087 | 0.35 | -0.02504 | -0.02504 | 4 |
| Cell_14 | 21.50-22.50 | 0.6961 | 0.18 | -0.05268 | -0.05268 | 0 |
| Cell_29 | 12.00-13.00 | 0.6933 | 0.17 | -0.05405 | -0.05405 | 0 |
| Cell_14 | 11.50-12.50 | 0.6143 | 0.08 | -0.06405 | -0.06405 | 0 |
| Cell_29 | 6.50-7.50 | 0.6041 | 0.3 | -0.02106 | -0.02106 | 0 |
| Cell_14 | 17.50-18.50 | 0.5989 | 0.1 | -0.05473 | -0.05473 | 0 |
| Cell_29 | 16.50-17.50 | 0.5942 | 0.34 | -0.01302 | -0.01302 | 2 |
| Cell_29 | 10.50-11.50 | 0.5832 | 0.27 | 0.0237 | 0.0237 | 9 |
| Cell_29 | 7.50-8.50 | 0.5747 | 0.19 | 0.03639 | 0.03639 | 4 |

## Appearance / Disappearance Candidates

These windows have changing peak counts/candidate density across pressure and
should be checked against indexed/refined phase assignments:

| cell | window_label | appearance_disappearance_score | peak_presence_fraction | presence_transitions | max_tier_ab_peak_count |
| --- | --- | --- | --- | --- | --- |
| Cell_14 | 9.50-10.50 | 0.7222 | 1 | 0 | 9 |
| Cell_14 | 8.50-9.50 | 0.5938 | 1 | 0 | 10 |
| Cell_14 | 10.00-11.00 | 0.5691 | 1 | 0 | 9 |
| Cell_29 | 13.00-14.00 | 0.5322 | 1 | 0 | 18 |
| Cell_29 | 9.00-10.00 | 0.5229 | 1 | 0 | 15 |
| Cell_29 | 14.50-15.50 | 0.5226 | 1 | 0 | 16 |
| Cell_14 | 14.50-15.50 | 0.5105 | 1 | 0 | 13 |
| Cell_14 | 6.00-7.00 | 0.4954 | 1 | 0 | 7 |
| Cell_14 | 16.50-17.50 | 0.4833 | 1 | 0 | 13 |
| Cell_29 | 16.50-17.50 | 0.4763 | 1 | 0 | 16 |

## Likely Static / Background Regions

The correlation workflow can shortlist stable regions, but the existing raw-2D
tracking remains the authority. In the current v2 result, Cell_29 has one
confirmed raw-2D static spot near 19.27 deg; Cell_14 is underpowered for static
spot judgment. Any 1D static candidate away from that confirmed region should
be treated as "manual-review required" rather than masked blindly.

## Raw 2D Manual Checks

Start with these windows because they are either static-like, strongly moving,
appearance/disappearance-like, or overlap with existing raw-2D track evidence:

| cell | window_label | raw2d_priority | static_background_score | motion_score | appearance_disappearance_score | raw2d_static_tracks | raw2d_moving_tracks |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Cell_29 | 17.00-18.00 | 0.925 | 0.2736 | 0.775 | 0.4345 | 0 | 1 |
| Cell_29 | 18.50-19.50 | 0.9117 | 0.1621 | 0.2888 | 0.4117 | 1 | 0 |
| Cell_29 | 19.00-20.00 | 0.8961 | 0.3961 | 0.2961 | 0.3133 | 1 | 0 |
| Cell_29 | 8.00-9.00 | 0.8811 | 0.7311 | 0.3228 | 0.2951 | 0 | 2 |
| Cell_29 | 10.00-11.00 | 0.8587 | 0.3483 | 0.7087 | 0.3219 | 0 | 4 |
| Cell_29 | 9.50-10.50 | 0.8313 | 0.6813 | 0.3101 | 0.4675 | 0 | 6 |
| Cell_14 | 10.00-11.00 | 0.8193 | 0.8193 | 0.1033 | 0.5691 | 0 | 0 |
| Cell_29 | 7.50-8.50 | 0.8129 | 0.6629 | 0.5747 | 0.2839 | 0 | 4 |
| Cell_29 | 9.00-10.00 | 0.8002 | 0.6502 | 0.5443 | 0.5229 | 0 | 9 |
| Cell_29 | 11.00-12.00 | 0.7807 | 0.6307 | 0.4147 | 0.4117 | 0 | 6 |
| Cell_29 | 16.50-17.50 | 0.7442 | 0.2318 | 0.5942 | 0.4763 | 0 | 2 |
| Cell_29 | 11.50-12.50 | 0.7408 | 0.5908 | 0.4612 | 0.2698 | 0 | 1 |
| Cell_29 | 10.50-11.50 | 0.7332 | 0.3743 | 0.5832 | 0.3964 | 0 | 9 |
| Cell_29 | 3.00-4.00 | 0.7225 | 0.7225 | 0.02219 | 0.3739 | 0 | 0 |
| Cell_14 | 9.50-10.50 | 0.7222 | 0.6544 | 0.1156 | 0.7222 | 0 | 0 |
| Cell_29 | 7.00-8.00 | 0.718 | 0.568 | 0.518 | 0.3245 | 0 | 2 |

## Static-Peak Caveat

Correlation can overestimate static peaks when a strong narrow artifact
dominates a window, when windows overlap a fixed diamond/gasket spot, or when a
sample peak happens to stay inside the same broad window. It can underestimate
static peaks when spotty texture makes a static spot intermittent, when a
static spot overlaps a moving sample peak, or when azimuthal integration smears
localized detector spots. The safest workflow is therefore:

1. use these pressure-window maps to shortlist stable windows;
2. inspect the local .xy plot and raw 2D detector image;
3. confirm static behavior with raw-2D centroid tracking;
4. only then mask confirmed non-sample peaks for final phase/EOS analysis.
