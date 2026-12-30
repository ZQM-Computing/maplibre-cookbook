# Installation and runtime prerequisites

## Browser-only examples

The repository contains standalone HTML examples; there is no Node package install or build step. Requirements:

- A modern browser (Chrome, Firefox, Safari, or Edge).
- Network access to unpkg for the pinned MapLibre GL JS 4.0.0 CDN assets.
- A local HTTP server is optional but recommended where browser `file://` restrictions apply.

From the repository root:

```bash
python3 -m http.server 8000
```

Open `http://127.0.0.1:8000/examples/01-vector-tiles/` in the browser. The README states that the examples load `maplibre-gl@4.0.0` from unpkg; inspect the HTML for exact script/style URLs and any integrity attributes before relying on CDN assets.

## Offline/restricted-network use

For offline or controlled deployments, vendor the exact MapLibre GL JS 4.0.0 distribution into a reviewed local asset directory and update example references deliberately. Preserve upstream license notices and verify the copied asset version/hash. Do not silently substitute a moving CDN version.

Map tile sources and glyph/sprite endpoints are separate external dependencies and may have their own terms, API keys, and availability. The browser library loading successfully does not validate tile access or data licensing.

**Status: no package/build install required; browser/CDN and optional local HTTP serving requirements documented.**
