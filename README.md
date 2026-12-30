# MapLibre Cookbook

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a> •
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg) ![GitHub](https://img.shields.io/github/stars/ZQM-Computing/maplibre-cookbook?style=social)
[![CI](https://github.com/ZQM-Computing/maplibre-cookbook/actions/workflows/ci.yml/badge.svg)](https://github.com/ZQM-Computing/maplibre-cookbook/actions/workflows/ci.yml)

A **MapLibre GL JS web-mapping cookbook** for interactive maps and browser-based geospatial visualization. Explore vector-tile rendering, custom layers, 3D terrain, map interactions, and performance tuning through standalone HTML examples that load MapLibre from a CDN. Intended for frontend developers and GIS teams; verify browser support, tile/source licensing, attribution, security policy, and deployment behavior before production use.


## Purpose and scope

### Who this is for

Web developers, GIS developers, and frontend engineers who need to put spatial data on a map in the browser without a framework toolchain.

## Status

**Status:** Active, public.

**What this repository is:** MapLibre GL JS patterns for frontend vector-tile rendering — custom layers, 3D terrain, performance tuning, and interactive maps, each example a single self-contained HTML file.

**What it contributes:** Part of the ZQM Computing public geospatial portfolio — practical, reviewable reference patterns for browser-based mapping. Examples are starting points for adaptation, not certified production components; validate data sources, licensing, security policy, accessibility, performance, and operational behavior in the target application. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification. This repository is standalone — no other repository or deployment depends on it.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

## Prerequisites

- A modern browser (Chrome, Firefox, Safari, Edge)
- Internet access for the MapLibre GL JS 4.x CDN (each example loads `maplibre-gl@4.0.0` from unpkg)

No install, no build. Clone the repo and open a file.

No package installation or build step is required. Clone the repository and open the examples; they load MapLibre GL JS 4.0.0 from the unpkg CDN, so a network connection is required.

*Part of [ZQM Computing](https://github.com/ZQM-Computing) — geospatial engineering, scientific computing, and infrastructure patterns; the geospatial arm of [ZQM Labs](https://zqmlabs.com), makers of Z's Quests & Mischief location games.*

## Quickstart

```bash
# Serve locally (avoids file:// restrictions on some browsers)
python3 -m http.server 8000

# Then open http://localhost:8000/examples/01-vector-tiles/
```

Or just double-click any `examples/*/index.html`.

## Examples / Patterns

### Usage

Each pattern is a self-contained, runnable example. Start from the
[Quickstart](#quickstart), then open any entry in the [Patterns](#patterns)
list and run it end to end. Copy the pattern into your own project and
swap in your data — the patterns are reference implementations, not a
package to install.

### Patterns

| # | Example | What it demonstrates |
| --- | --------- | ---------------------- |
| 01 | `01-vector-tiles` | Rendering MVT vector tiles from a public tile source |
| 02 | `02-custom-layers` | Fill, line, symbol, circle, and heatmap layers |
| 03 | `03-3d-terrain` | Terrain exaggeration and 3D buildings |
| 04 | `04-performance` | Glyphs, sprites, and tile-loading optimization |
| 05 | `05-postgis-mvt` | Client-side rendering of MVT tiles generated server-side with PostGIS `ST_AsMVT` (see the pattern notes in the file for the SQL side) |
| 06 | `06-interactive-map` | Full-featured interactive map combining the earlier patterns |

Example 05 is client-side only: it shows how to consume MVT tiles in MapLibre, and documents the `ST_AsMVT` query shape you'd serve them from. For the server side, see [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook).

### Repository layout

```text
maplibre-cookbook/
├── examples/
│   ├── 01-vector-tiles/index.html
│   ├── 02-custom-layers/index.html
│   ├── 03-3d-terrain/index.html
│   ├── 04-performance/index.html
│   ├── 05-postgis-mvt/index.html
│   └── 06-interactive-map/index.html
├── README.md
├── LICENSE
└── CONTRIBUTING.md
```

## Validation

### Validation

CI runs repository documentation checks and Python structural tests that inspect selected example files and SQL/API patterns. It does not launch a browser or verify map rendering, tile availability, accessibility, or console behavior. Treat browser validation as a manual smoke test:

1. Serve the repository with `python3 -m http.server 8000`.
2. Open each example in a current supported browser and inspect the developer console and network panel.
3. Confirm the map style, glyphs, sprites, and tile sources load; verify attribution and source licensing.
4. Exercise the documented interactions, keyboard navigation, responsive layout, and expected failure behavior when a remote source is unavailable.
5. Record the browser/version and external source used when reporting a validation result.

A successful manual smoke test is evidence for that browser and test session only; it is not a cross-browser or production-readiness certification.

### Documentation and validation

For setup instructions, reproducible examples, data provenance, CRS/SRID assumptions, security guidance, and dependency labels, follow the [ZQM geospatial repository documentation standard](https://github.com/ZQM-Computing/geospatial-cookbooks/blob/main/docs/repository-documentation-standard.md).

The configured CI workflow is the source of truth for automated checks. A passing workflow establishes only that its checks passed for that commit; it does not certify production deployment or prove that every dependency and operating environment was covered.

## Coordinate reference systems and spatial semantics

MapLibre GL JS renders in a Web Mercator map view (EPSG:3857) while common GeoJSON inputs use WGS 84 longitude/latitude coordinates (longitude, latitude; EPSG:4326/CRS84 semantics). Vector tile sources follow their tile-source specification and may encode data in Web Mercator tile coordinates. Do not treat screen pixels, zoom levels, or map-view distances as survey measurements or projected engineering units. Confirm each source's CRS, tile scheme, attribution, and transformation behavior before analysis.

## Data provenance and licensing

Examples reference public demonstration tiles and remote style/source assets; they are not bundled authoritative datasets. Availability, content, attribution requirements, and license terms are controlled by the respective providers and may change independently of this repository. Verify the provider's current terms and attribution before reuse or publication. No live tile service, hosted style, or guaranteed external endpoint is supplied by this cookbook.

## Performance and operational limits

### Performance and operational limits

Examples are standalone browser demonstrations, not a production map application. Rendering performance depends on browser/device, tile source, network latency, style complexity, feature density, and zoom. CI does not render maps or measure frame rate, memory, accessibility, or tile-service capacity. Test representative data and target devices before deployment.

## Security

The examples load MapLibre GL JS and map assets from external HTTPS providers; this requires network access and exposes requests to those providers. Apply an appropriate Content Security Policy, restrict allowed tile/style origins, review remote assets, and avoid embedding credentials or signed URLs in public HTML. Treat feature properties and popup content as untrusted; escape or safely construct user-controlled content rather than inserting raw HTML. Do not assume the cookbook's static examples provide authentication, authorization, privacy controls, or production hosting.

## Relationships

### Relationships

- **Vector-tile and source patterns:** [MapLibre GL JS documentation](https://maplibre.org/maplibre-gl-js/docs/) describes the renderer; the examples here are standalone and do not depend on a ZQM-hosted tile service.
- **Data production references:** [GDAL/OGR](https://github.com/ZQM-Computing/gdal-cookbook), [COG](https://github.com/ZQM-Computing/cog-cookbook), and [STAC](https://github.com/ZQM-Computing/stac-cookbook) cover adjacent data preparation/discovery workflows, not runtime dependencies.
- **Portfolio index:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) is a documentation index.

### Related repositories

- [postgis-cookbook](https://github.com/ZQM-Computing/postgis-cookbook) — PostGIS SQL examples: spatial indexing, joins & KNN, SRID management, vector tiles, data quality, partitioning
- [duckdb-spatial-cookbook](https://github.com/ZQM-Computing/duckdb-spatial-cookbook) — DuckDB Spatial patterns for analytical geospatial SQL: GeoParquet, spatial joins, KNN, H3 aggregation — no server required
- [pgrouting-cookbook](https://github.com/ZQM-Computing/pgrouting-cookbook) — pgRouting network analysis on PostGIS: shortest path, driving distance, isochrones, turn restrictions, traffic-aware routing
- [geopandas-cookbook](https://github.com/ZQM-Computing/geopandas-cookbook) — GeoPandas/Shapely patterns for Python geospatial workflows: spatial joins, CRS handling, overlays, interpolation, performance
- [gdal-cookbook](https://github.com/ZQM-Computing/gdal-cookbook) — GDAL/OGR command-line patterns: conversion, reprojection, clipping, mosaicking — runnable examples; validate against your GDAL version and target data
- [stac-cookbook](https://github.com/ZQM-Computing/stac-cookbook) — STAC patterns for geospatial data discovery: catalogs, item validation, search API, bulk operations, cloud deployment
- [cog-cookbook](https://github.com/ZQM-Computing/cog-cookbook) — Cloud Optimized GeoTIFF patterns: creation, validation, TiTiler serving, xarray integration, performance benchmarking
- [geoparquet-cookbook](https://github.com/ZQM-Computing/geoparquet-cookbook) — GeoParquet patterns for columnar geospatial analytics: partitioning, predicate pushdown, DuckDB/Spark integration
- [h3-cookbook](https://github.com/ZQM-Computing/h3-cookbook) — H3 hexagonal grid patterns: indexing, aggregation, visualization, grid comparisons, performance benchmarks
- [qgis-resources](https://github.com/ZQM-Computing/qgis-resources) — QGIS expressions, PyQGIS snippets, Processing scripts, styles, and QField field-collection guides
- [geospatial-api-reference](https://github.com/ZQM-Computing/geospatial-api-reference) — OGC API – Features reference implementation with FastAPI and PostGIS backends
- [ollama-fleet-cookbook](https://github.com/ZQM-Computing/ollama-fleet-cookbook) — Ollama fleet operations: model management, health checks, load-spreading, VRAM budgeting, dependency-light RAG
- [proxmox-ceph-operations](https://github.com/ZQM-Computing/proxmox-ceph-operations) — Proxmox VE + Ceph operations runbooks: health checks, backup discipline, OSD replacement, upgrade checklists
- [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) — Umbrella index for all ZQM geospatial pattern repos

## Maintenance

### Maintenance

Maintained by ZQM Computing. The examples load MapLibre GL JS 4.0.0 from unpkg; browser and remote-source behavior can change independently. The configured CI validates repository structure and selected source patterns only. Manual browser smoke-test evidence applies only to the recorded browser, session, and remote sources.

### Roadmap

- PMTiles single-file tiles as a vector source
- Deck.gl overlay interop sketch
- Offline/service-worker tile caching

## Contributing

See [CONTRIBUTING.md](https://github.com/ZQM-Computing/maplibre-cookbook/blob/main/CONTRIBUTING.md). Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

MIT — see [LICENSE](LICENSE).

<!-- ZQM-FOOTER-START -->
<!-- markdownlint-disable MD033 -->
---

<p align="center">
  <em>Play more. Plan less.</em><br>
  <a href="https://zqmlabs.com">zqmlabs.com</a> •
  <a href="https://github.com/ZQM-Labs">ZQM Labs</a> •
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-FOOTER-END -->
