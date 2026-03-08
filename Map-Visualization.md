# Map Visualization

The map page (`/map`) provides an interactive geospatial view of Dubai real estate transactions using **deck.gl** layers rendered on a **MapLibre GL JS** dark basemap.

## Architecture

deck.gl is integrated via the `MapboxOverlay` pure JavaScript API (no React wrapper), which avoids React 19 compatibility issues. The overlay renders GPU-accelerated layers directly on top of the MapLibre map.

**Packages used:**
- `@deck.gl/core` — Core library
- `@deck.gl/layers` — ScatterplotLayer
- `@deck.gl/aggregation-layers` — HeatmapLayer, HexagonLayer
- `@deck.gl/mapbox` — MapboxOverlay (works with MapLibre)
- `maplibre-gl` — Base map rendering

## View Modes

Three visualization modes, selectable via the toggle bar:

### Circles (ScatterplotLayer)
- Each area is a colored circle
- **Size** = total transaction volume (sqrt-scaled)
- **Color** = transaction group (blue = Sales, orange = Mortgage, green = Gifts, gray = Other)
- Hover shows: area name, group, transaction count, average amount, volume, price/sqm
- Click opens the detail panel

### Heatmap (HeatmapLayer)
- GPU-accelerated Gaussian Kernel Density Estimation
- **Intensity** = total transaction volume
- Color ramp: blue → cyan → green → yellow → orange → red
- Transparent interaction layer on top allows hover and click
- Best for identifying high-activity zones at a glance

### 3D Hexagon (HexagonLayer)
- 3D extruded hexagonal bins
- **Height** = log10 of aggregated volume (compressed to avoid extreme outliers)
- **Color** = aggregated volume (same color ramp as heatmap)
- `upperPercentile: 95` clips extreme outlier heights
- Hover shows area names within the hex cell, transaction counts, total volume
- Click opens detail panel for the nearest area
- Spatial proximity lookup (~1.5km radius) matches hex bins to source data

## Filters

### Top Filter Bar
- **Group** dropdown: All / Sales / Mortgages / Gifts
- **Type** dropdown: All / Unit / Villa / Land / Building
- **Year** range inputs

### Time Slider
Dual-range slider for year filtering. The active range is highlighted with the primary color. Dragging either handle updates the year filter and re-fetches data from the API.

### Legend Toggle (Circles mode only)
Click group names in the bottom-left legend to show/hide transaction groups. Hidden groups are grayed out with strikethrough text.

## Summary Stats Bar

Floating bar at the top center of the map showing:
- **Areas** — Count of unique areas visible
- **Transactions** — Total transaction count
- **Volume** — Total volume in AED (formatted as M/B for millions/billions)

Stats update dynamically based on filters and hidden groups.

## Detail Panel

Clicking an area (circle, heatmap point, or hex cell) opens a slide-in panel from the right with cross-dataset statistics:

- **Transactions** — Count, average/min/max price, average area (sqm)
- **Rent Contracts** — Count, average/min/max annual rent, average area
- **Valuations** — Count, average/min/max value, average area

Data is fetched from `GET /areas/{area_name}/summary`.

## Basemap

Uses CARTO Dark Matter style (`dark-matter-gl-style`) for maximum contrast with the colorful visualization layers. Map initializes with:
- Center: Dubai (55.22, 25.15)
- Zoom: 10.5
- Pitch: 40° (slight tilt for 3D effect)
- Bearing: -10°
