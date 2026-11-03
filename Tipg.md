# tiPg / eoAPI Vector & Timeseries

Supports integrating PostGIS-backed vector and timeseries data served via [tiPg](https://developmentseed.org/tipg/) (eoAPI).

|Element|Type|Description|
|---|---|---|
|Name|string| Must be set to `"tipg"` |
|EndPoint|string| Base URL of the tiPg OGC API instance (e.g., `https://eoapi.../vector/`) |
|CollectionId|string| Canonical root collection identifier in PostGIS (e.g., `public.e10a1` or `public.modis_snpp_2023`) |
|TilesCollection|string| Optional override for vector tile collection or function. Auto-infers based on Locations: `<root>_geometries_for_date` (2-table) or `<root>_for_date` (1-table) |
|TimesCollection|string| Optional override for 1-table timestamp querying. Auto-infers to `<root>` |
|LocationsCollection|string| Optional override for 2-table location geometries. Auto-infers to `<root>_geometries` |
|TimeseriesCollection|string| Optional override for 2-table per-location timeseries function. Auto-infers to `<root>_timeseries_by_id` |
|TimeParameter|string| Column name holding the timestamp (e.g., `time`, `date_time`, `obs_date`). Default: `time` |
|Aggregation|string| Temporal resolution used to aggregate timestamps into unique STAC items (`day`, `month`, `year`). Default: `day` |
|QueryParam|string| Query parameter name passed to parameterized tile functions (e.g., `target_date`). Default: `target_date` |
|DataProjection|Projection| Projection used to derive the TileMatrixSet identifier for vector tiles (e.g., `EPSG:3857`) |
|Style|string| Absolute URL or relative path to openlayers flat style file used for rendering |
|Bbox|[number]| Spatial bounding box coordinates `[minx, miny, maxx, maxy]` |
|OverwriteBBox|[number]| Overwrites collection spatial extent |
|InputData|[InputDataItem]| Optional list of raster snapshot mapping definitions |

## InputDataItem

|Element|Type|Description|
|---|---|---|
|Identifier|string| Value matched against `input_data` column from the timeseries table for each row |
|Url|string| URL of the raster WMS or XYZ endpoint |
|Type|string| Service type (`XYZ` or `WMS`) |
|Layers|string| WMS layer name |
|TimeDelta|number| Time delta in minutes for WMS TIME dimension window |
|DateFormat|string| Date format string for XYZ URL placeholder `{time}` (e.g., `%Y_%m_%d`) |
|SiteMapping|object| Key/value replacements for `{site}` placeholder in XYZ URLs matched with `aoi_id` |

### Example (2-Table Approach with Locations & InputData)
```yaml
Resources:
  - Name: tipg
    EndPoint: https://eoapi.workspace.eodashboard-operations.hub-otc-sc.eox.at/vector/
    CollectionId: public.e10a1
    Style: https://raw.githubusercontent.com/eurodatacube/eodash-assets/refs/heads/main/defaults/features_style.json
    Bbox: [-6.85, 37.18, 14.8, 53.6]
    InputData:
      - Identifier: "Sentinel 2 L2A"
        Url: "https://services.sentinel-hub.com/ogc/wms/"
        Type: "WMS"
        Layers: "SENTINEL-2-L2A-TRUE-COLOR"
```
