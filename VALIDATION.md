# TopoTool v2.0 validation
**Test date:** December 26, 2026 · **Python:** 3.12.16 · **Streamlit:** 1.69.0

## Automated verification

`python -m unittest discover -s tests -v`: **11/11 passed.**

- Standard and legacy TWI equations, flat minimum-slope handling, NoData handling.
- Projected 30 m grid, grid size limits and source tile calculation.
- Uploaded DEM-to-ZIP workflow, raster metadata, masks, exact TWI from exported accumulation and slope, PDF and HTML.
- GeoJSON boundary validation and archive traversal protection.
- Mocked U.S. county/SVI and Google Open Buildings clipping/coverage.
- Offline city searches, country-only search, duplicate city disambiguation, accent-insensitive lookup, geodesic bounds and rejected edge cases.
- Streamlit AppTest initial render, Beirut city selection, coordinate persistence when changing area selection, synthetic terrain run with full valid coverage, 12 download controls, and stale-run warning after changing TWI convention.

Browser-location JavaScript was syntax-checked and tested with mocked browser geolocation success, denied permission, and insecure context; no request occurs until the button is clicked. Actual visitor browser permission and Streamlit Community Cloud embedding behavior still need to be verified after deployment. If location is denied or blocked, city search and coordinates remain available.

## Live terrain regression

Both previously deployed apps were tested using the same Arlington, Texas AOI on December 26, 2026. Their actual output archives were downloaded and inspected. The new v2.0 backend then ran against the live online Mapzen source for the same AOI, with footprints disabled.

- Bounds (west, south, east, north): -97.132, 32.726, -97.113, 32.742.
- Approximate area: 3.16 km².
- Fixed 30 m UTM Zone 14N (EPSG:32614).
- v2.0 buffer: 300 m; minimum slope: 0.10°; standard TWI convention.

| Measure | Original v1.1.9 | Previous CT-TWI | New v2.0 backend |
|---|---:|---:|---:|
| Min elevation (m) | 179.424 | 179.427 | 179.427 |
| Max elevation (m) | 201.000 | 201.000 | 201.000 |
| Mean slope (degrees) | 1.160 | 1.154 | 1.154 |
| Max accumulation (cells) | 1,553 | 1,856 | 1,856 |
| Mean TWI | 8.915 | 9.279 | 8.921 |
| Maximum TWI | 15.331 | 15.941 | 15.941 |
| Valid TWI pixels | 3,336 | 3,510 | 3,510 |
| Valid TWI / valid AOI DEM pixels | 94.9% | 100.0% | 100.0% |

v2.0 successfully downloaded the terrain tile, calculated slope and D8 routing, and exported a valid ten-file ZIP. Every finite TWI pixel was verified against `ln(N × 30 / tan(max(slope, 0.1°)))` within floating-point tolerance. The standard mean is closer to v1.1.9's mean for this area. This does not establish per-cell equality or superior accuracy; raster grids, buffers, and derivative methods differ. The original v1.1.9 code was not inspected; its equation was verified against the exported rasters.

## Remaining checks after deployment

- Deploy in a new Streamlit Cloud app with Python 3.12 and verify loading.
- Test real browser location on HTTPS (permission granted/denied); when appropriate also test embedded browsers.
- Test draw/edit polygon and boundary upload with a browser.
- Test footprint providers for the intended study area (these are optional external data-dependent functions; fixture tests passed in v2.0).
- Validate TWI for different catchments and known reference data before publication or engineering applications.

The original and previous CT-TWI live applications were **not modified**.
