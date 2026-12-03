# Gaia Blue thesis analysis preview

Serve this directory over HTTPS. On GitHub Pages, publish main from the repository root and visit /gaia-blue-explorer-hhh/app/. In Edge, open Apps > Install this site as an app. Open Gaia Blue Explorer from Windows Start. In Edge's app management page, use the app's shortcut option if offered by the browser version. Install and relaunch must be checked before release.

## CTD review

Open a Sea-Bird ASCII CNV. Use the profile variable selector to inspect the depth plot, then inspect the candidate downcast and individual screening flags. Thresholds are analyst settings and must be justified for a particular cast. The CSV retains pressure, paired temperatures, the input flag, findings, and screening settings. The original source file remains unchanged.

## VM-ADCP review

Use an independently verified, motion-corrected earth-frame reference product. Confirm export compatibility for the actual instrument and file using the Teledyne or CODAS workflow documented in the scientific decisions. Transform the exported rows into the following UTF-8 interchange layout. Supply one row per UTC ensemble/bin. Depth is positive down. Leave percent-good and error velocity empty if unavailable. Import declarations do not establish scientific validity.

```csv
# GAIA-ADCP-1
# source=Synthetic example
# frame=earth
# motion_correction=Synthetic example with no platform motion
utc,depth_m,east_m_s,north_m_s,percent_good,error_velocity_m_s
2026-01-01T12:00:00Z,10,0.3,0.4,90,0.01
2026-01-01T12:00:00Z,20,0.2,0.1,45,0.17
```

The example is synthetic. Select a timestamp to inspect its vertical profile and QC. Bearings describe the direction toward which the current flows. The CSV exports all bins and their screening settings and evidence.

## Private pilot verification

One complete 22,586,370-byte CNV was checked independently by parsing its rows in Python and comparing the app's scan count (119,439) and temperature disagreement count (7,167 at 0.05 °C). This is an implementation cross-check, not an instrument accuracy assessment or a validation against Sea-Bird output. The synthetic ADCP test reproduced 0.5 m/s and a bearing of 36.86989765° from components of 0.3 east and 0.4 north. A real independent ADCP reference is still required. No real survey files are included in this repository.
