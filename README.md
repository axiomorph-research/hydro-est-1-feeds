# HYDRO-EST-1 — Experimental River-Stage & Pre-Flood Telemetry Feed

**Organization:** `axiomorph-research`  
**Feed ID:** `HYDRO-EST-1` (Experimental River-Stage Monitoring Feed)  
**Cadence:** Automated 15-minute UTC snapshots across 12 U.S. USGS/NWPS river basins  
**Contact:** `feedback@axiomorph-research.org`

> **Safety & Research Disclaimer:** `HYDRO-EST-1` is an experimental scientific research feed publishing strictly black-box operational status outputs alongside public USGS NWIS stage readings and NOAA NWPS flood thresholds (no proprietary models, thresholds, or source code). It is **not** an official emergency warning service and must never be used for life-safety decisions. Always consult official National Weather Service flood advisories and warnings at [water.noaa.gov](https://water.noaa.gov).

## Live Feed Summary
- **Last Updated (UTC):** `2026-12-26T20:28:09+00:00`
- **Monitored Basins:** `12`
- **Active Pre-Flood / Flood Alerts:** `0` (`Watch: 0`)

## Monitored Basins Snapshot
| Basin | Region | USGS ID | NWPS LID | Stage (ft) | Minor Flood (ft) | 24h RFC Peak (ft) | Status |
|---|---|---|---|---:|---:|---:|---|
| French Broad @ Asheville, NC | Appalachia | `03451500` | `AVLN7` | 4.23 | 9.5 | 4.00 | `NORMAL` |
| Congaree @ Columbia, SC | Southeast | `02169500` | `COLS1` | 11.86 | 19.0 | 10.70 | `NORMAL` |
| Delaware @ Trenton, NJ | Northeast | `01463500` | `TREN4` | 14.90 | 20.0 | 16.30 | `NORMAL` |
| Guadalupe @ Spring Branch, TX | TX Hill Country | `08167500` | `SRGT2` | 2.56 | 30.0 | 2.60 | `NORMAL` |
| Kentucky @ Frankfort, KY | Ohio Valley | `03287500` | `FFTK2` | 8.71 | 31.0 | 8.70 | `NORMAL` |
| Mississippi @ St. Louis, MO | Midwest | `07010000` | `EADM7` | 2.77 | 30.0 | 4.30 | `NORMAL` |
| Potomac @ Little Falls, MD/DC | Mid-Atlantic | `01646500` | `BRKM2` | 7.85 | 10.0 | 7.80 | `NORMAL` |
| Red River @ Fargo, ND | Northern Plains | `05054000` | `FGON8` | 14.05 | 18.0 | n/a | `NORMAL` |
| Russian River @ Guerneville, CA | California | `11467000` | `RIOC1` | 11.10 | 32.0 | 19.34 | `NORMAL` |
| Skagit @ Mount Vernon, WA | Pacific NW | `12200500` | `MVEW1` | 14.81 | 28.0 | 14.74 | `NORMAL` |
| South Platte @ Englewood, CO | Front Range | `06711565` | n/a | 1.23 | 8.0 | n/a | `NORMAL` |
| Whiteoak Bayou @ Houston, TX | Gulf Urban | `08074500` | `HGTT2` | 8.13 | 32.0 | n/a | `NORMAL` |

## Machine-Readable Feed Artifacts (`feeds/`)

| Artifact | Format | Description |
|---|---|---|
| [`feeds/hydro_basin_status.json`](feeds/hydro_basin_status.json) | JSON | Latest 12-basin snapshot pairing public USGS stage/flow readings and NOAA NWPS flood stages with coarse black-box operational status (`NORMAL`, `WATCH`, `PRE_FLOOD_ALERT`, `ACTIVE_FLOOD`). |
| [`feeds/hydro_alerts_log.csv`](feeds/hydro_alerts_log.csv) | CSV | Timestamped public ledger of `PRE_FLOOD_ALERT` and `ACTIVE_FLOOD` transitions logged by `HYDRO-EST-1`. |
| [`feeds/hindcast_verification.json`](feeds/hindcast_verification.json) | JSON | Causal historical hindcast verification summary covering 2 initial reference cases: Hurricane Helene at USGS `03451500` / `AVLN7` (`+5.25` hours lead time prior to Minor Flood Stage `9.5 ft`) and the Potomac River Jan 2024 near-miss at USGS `01646500` / `BRKM2` (`8.24 ft` peak `< 10.0 ft` Minor Flood Stage), with `0` false alarms across two `32`-day quiet control windows. |

## Acknowledgments
Public hydrological observations, flood stage definitions, and river forecast baselines are sourced from:
- **U.S. Geological Survey (USGS)** — National Water Information System (NWIS) Instantaneous Values API.
- **NOAA / National Weather Service** — National Water Prediction Service (NWPS) official gauge metadata and River Forecast Center (RFC) 24-hour stage forecasts.

## Community & Feedback
For telemetry schema questions, basin suggestions, or verification inquiries, please open an issue, reach us on Bluesky at [@axiomorph-research.bsky.social](https://bsky.app/profile/axiomorph-research.bsky.social), or email `feedback@axiomorph-research.org`.

## Citation
```bibtex
@dataset{axiomorph_hydro_est_1_2026,
  author    = {Melcher, Dan and {Axiomorph Research}},
  title     = {{HYDRO-EST-1: Experimental River-Stage and Pre-Flood Telemetry Public Feed}},
  year      = {2026},
  publisher = {GitHub},
  url       = {https://github.com/axiomorph-research/hydro-est-1-feeds},
  license   = {CC0-1.0}
}
```

## License
These public telemetry feeds and hindcast verification summaries are dedicated to the public domain under [CC0 1.0 Universal](LICENSE).
