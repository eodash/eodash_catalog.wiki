
Following resource types are supported:
* [Raw sources](#raw-sources):
  - COG source
  - GeoJSON source
  - FlatGeobuf source
  - vectortile source
  - MapboxStyle source
* [SentinelHub](#sentinel-hub-sh)
* [SentinelHub WMS](#sentinel-hub-wms)
* [GeoDB](#geodb)
* [GeoDB Features](#geodb-features)
* [WMS](#WMS)
* [VEDA](#veda) - Visualization, Exploration, and Data Analysis
* [XCube Server](#xcube-server)
* [Copernicus Marine Data Store WMTS](#copernicus-marine-data-store-wmts)
* [rasdaman WCS](#rasdaman-wcs)
* [tiPg](#tipg)


All resources share following properties:

|Element|Type|Description|
|---|---|---|
|DataProjection|[Projection](Projection)| Projection in which the resource is provided or requested|


Further parameters (even if shared) are listed per resource type to make clear what is needed to define that specific resource type.

# Raw sources

For cloud optimized files available publicly online. Can be vector or raster data.

|Element|Type|Description|
|---|---|---|
|Name|string| Resource name, can be either `COG source`, `GeoJSON source`, `FlatGeobuf source`, `MapboxStyle source` or `vectortile source`|
|Style|string| Url to style open layer flat style file used for rendering resource|
|idProperty|string| Optional Used for vectortile source to pass through an [idProperty MVT](https://openlayers.org/en/latest/apidoc/module-ol_format_MVT-MVT.html) value |
|layers|[string]| Optional Names of layers to read from vector tile - see [layers MVT](https://openlayers.org/en/latest/apidoc/module-ol_format_MVT-MVT.html) |
|applyOptions|object| Optional applyOptions to pass to the ol-mapbox-style [apply function](https://openlayers.org/ol-mapbox-style/functions/apply.html) |
|BBox|[number]| Bounding box coordinates for the data defined as part of the TimeEntries |
|TimeEntries|[TimeEntry]| List of TimeEntry objects |
|Attribution|string| Optional attribution string for defined data |
|MergeAssets|boolean|Optional way how to disable merging of multiple assets of the same type into one feature
|ParquetSource|string| Optional url pointing to compatible parquet file. (If used: TimeEntries array needs to be empty, no need to define Style property)  |

## TimeEntry

|Element|Type|Description|
|---|---|---|
|Time|string| Datetime string in [ISO_8601](https://en.wikipedia.org/wiki/ISO_8601) format |
|Assets|[Asset]| List of Asset items that have `Identifier`: String to be used as asset identifier; `File`: Url to the online available file resource|
|Attribution|string| Optional attribution string for defined data |

### Example
```
Resources:
  - Name: FlatGeobuf source
    Style: https://url.to/style.json
    Bbox: [-50, 59, -39, 65]
    TimeEntries:
      - Time: "20240813T200000Z"
        Assets:
          - Identifier: "20240813T200000Z"
            File: https://url.to/flatgeobuffile.fgb
```


# Sentinel Hub (SH)

In order to integrate a SH dataset a client id and secret needs to be configured for catalog access, also the collection id is needed for BYOC datasets, not only the layer id.

|Element|Type|Description|
|---|---|---|
|EndPoint|string| Url to resource endpoint, usually `https://services.sentinel-hub.com`|
|Name|string| `Sentinel Hub`|
|Type|string| Can either be `byoc` or `zarr` depending on the data type used for the collection|
|CollectionId|string| Identifier of the underlying dataset in SH (looks like a hash)|
|LayerId|string| Identifier for configured visualization (WMS) layer in SH |
|Attribution|string| Optional attribution string for defined data |
|RemoveWebMapLinks|boolean|If false, prevents removal of existing web-map-links from the source STAC items before adding new ones. Defaults to true.|

# Sentinel Hub WMS
This endpoint is intended to allow manually defining locations and times for public sentinelhub collections. This is a very specific use case that will probably not be needed by an external integrator.
*Requires [Locations definition](https://github.com/eodash/eodash_catalog/wiki/Locations) which provide areas and times!*

|Element|Type|Description|
|---|---|---|
|EndPoint|string| Url to resource endpoint, usually `https://services.sentinel-hub.com`|
|Name|string| `Sentinel Hub WMS`|
|CollectionId|string| Identifier of the underlying [public dataset in SH](https://collections.sentinel-hub.com/) |
|LayerId|string| Identifier for configured visualization (WMS) layer in SH |
|Attribution|string| Optional attribution string for defined data |
|TileSize|number| Optional tilesize value to be used in requests (defaults to `512`)| 
|RemoveWebMapLinks|boolean|If false, prevents removal of existing web-map-links from the source STAC items before adding new ones. Defaults to true.|
# GeoDB 

|Element|Type|Description|
|---|---|---|
|EndPoint|string| Url to GeoDB instance, usually https://xcube-geodb.brockmann-consult.de/<instance>/<instanceId>|
|Name|string| `GeoDB`|
|Database|string| Identifier of the database containing the collection in geoDB|
|CollectionId|string| Identifier of the table/collection containing the data|
|MapTimesCollection|string| Optional parameter to specify another collection which will be used for getting map times based on match of aoi_id (used for E13d)
|Style|string|Url to style open layer flat style file (relative to assets or absolute) used for rendering the features|
|FeatureCollection|string|Optional identifier for geoDB collection that holds the detections/features represented by the original selection|
|AdditionalQueryString|string| Optional query parameters to be appended to the postgrest query |
|IdKey|string| Optional name of column to use for value of ID of the STAC Item. Default value: `city` |
|InputData|[InputData Object]|List of input data object that can be matched against the input_data field identifier parameter available in geodb, in order to visualize this in eodash instance `Locations: True` needs to be added to the collection configuration |

# GeoDB Features

Special case to visualize geoDB data as features on the map. eodash requires data to have a time property.

|Element|Type|Description|
|---|---|---|
|EndPoint|string| Url to GeoDB instance, usually https://xcube-geodb.brockmann-consult.de/<instance>/<instanceId>|
|Name|string| `GeoDB Features`|
|Database|string| Identifier of the database containing the collection in geoDB|
|TimeParameter|string|Identifier for the geoDB property that should be used to extract time information of the features|
|CollectionId|string| Identifier of the table/collection containing the data|
|Query|string| Query to be used to fetch the features, e.g. `select=geometry&date=like.{{date_time}}%`|
|Aggregation|string| How should feature be aggregated, can be either `hour`, `day`, `month`, `year`|
|Style|string|Url to style open layer flat style file (relative to assets or absolute) used for rendering the features|
|OverwriteBBox|[number]|Bounding box coordinates to use for the data|

## InputData Object

|Element|Type|Description|
|---|---|---|
|Identifier|string|Identifier to be matched against input_data field in geodb|
|Url|string|Url for the service to be used|
|Type|string|Tested with `WMS|
|Layers|string|String with comma separated layers to be used (for WMS case)|
|TimeDelta|number| Optional parameter interpreted as minuted delta, if datetime requested is expected to be an interval instead of just a timestamp|



# WMS

|Element|Type|Description|
|---|---|---|
|EndPoint|string| Url to WMS endpoint|
|Name|string| `WMS`|
|Type|string| If WMS layer contains a time domain the type `Time` should be added to parse the capabilities of the service|
|LayerId|string| Identifier of WMS layer to be displayed|
|Styles|[string]| List of styles to be added to the request when visualizing the data|
|Version|string| Optional version string (defaults to `1.3.0`), options are `1.1.0`.|
|TileSize|number| Optional tilesize value to be used in requests (defaults to `512`)| 
|Rasterform|string, object, boolean| Interactive form configuration for visualization parameters (sliders, dropdowns). Set to `false` to disable completely, or provide a URL/Object to override the auto-generated form with a valid [eox-jsonform config](https://eox-a.github.io/EOxElements/?path=/story/elements-eox-layercontrol--layer-config). Defaults to `true` (auto-generation).|
|Attribution|string| Optional attribution string for defined data |

# VEDA
|Element|Type|Description|
|---|---|---|
|EndPoint|string| Url to endpoint, usually `https://openveda.cloud/api/stac`|
|Name|string| `VEDA`|
|Type|string| Can either be `tiles` or `cog`|
|CollectionId|string| Identifier of the VEDA collection to be integrated
|ColormapName|string| Name of the colormap used for visualizing the data, following are available: accent, accent_r, afmhot, afmhot_r, autumn, autumn_r, binary, binary_r, blues, blues_r, bone, bone_r, brbg, brbg_r, brg, brg_r, bugn, bugn_r, bupu, bupu_r, bwr, bwr_r, cfastie, cividis, cividis_r, cmrmap, cmrmap_r, cool, cool_r, coolwarm, coolwarm_r, copper, copper_r, cubehelix, cubehelix_r, dark2, dark2_r, flag, flag_r, gist_earth, gist_earth_r, gist_gray, gist_gray_r, gist_heat, gist_heat_r, gist_ncar, gist_ncar_r, gist_rainbow, gist_rainbow_r, gist_stern, gist_stern_r, gist_yarg, gist_yarg_r, gnbu, gnbu_r, gnuplot, gnuplot2, gnuplot2_r, gnuplot_r, gray, gray_r, greens, greens_r, greys, greys_r, hot, hot_r, hsv, hsv_r, inferno, inferno_r, jet, jet_r, magma, magma_r, nipy_spectral, nipy_spectral_r, ocean, ocean_r, oranges, oranges_r, orrd, orrd_r, paired, paired_r, pastel1, pastel1_r, pastel2, pastel2_r, pink, pink_r, piyg, piyg_r, plasma, plasma_r, prgn, prgn_r, prism, prism_r, pubu, pubu_r, pubugn, pubugn_r, puor, puor_r, purd, purd_r, purples, purples_r, rainbow, rainbow_r, rdbu, rdbu_r, rdgy, rdgy_r, rdpu, rdpu_r, rdylbu, rdylbu_r, rdylgn, rdylgn_r, reds, reds_r, rplumbo, schwarzwald, seismic, seismic_r, set1, set1_r, set2, set2_r, set3, set3_r, spectral, spectral_r, spring, spring_r, summer, summer_r, tab10, tab10_r, tab20, tab20_r, tab20b, tab20b_r, tab20c, tab20c_r, terrain, terrain_r, twilight, twilight_r, twilight_shifted, twilight_shifted_r, viridis, viridis_r, winter, winter_r, wistia, wistia_r, ylgn, ylgn_r, ylgnbu, ylgnbu_r, ylorbr, ylorbr_r, ylorrd, ylorrd_r|
|Rescale|[float,float]| Minimum and maximum values for rescaling the data |
|Bidx|int| Required if using type `cog` Band index for data, usually will be 1 |
|Assets|[string]| Required for type `tiles` List of assets to be used for tiles|
|ColorFormula|string| Required for type `tiles` colorformula to be applied for rendering of tiles|
|Nodata|number| Optional nodata override on source data |
|Rasterform|string, object, boolean| Interactive form configuration for visualization parameters (sliders, dropdowns). Set to `false` to disable completely, or provide a URL/Object to override the auto-generated form with a valid [eox-jsonform config](https://eox-a.github.io/EOxElements/?path=/story/elements-eox-layercontrol--layer-config). Defaults to `true` (auto-generation).|
|Attribution|string| Optional attribution string for defined data |
|RemoveWebMapLinks|boolean|If false, prevents removal of existing web-map-links from the source STAC items before adding new ones. Defaults to true.|
# XCube Server

Example xcube datacube server endpoint https://api.earthsystemdatalab.net/api/ogc/collections/datacubes

|Element|Type|Description|Example|
|---|---|---|---|
|EndPoint|string| Url to XCube Server API endpoint | https://sampleurl.com/api|
|Name|string| Fixed to `xcube` |`xcube`|
|Type|string| Fixed to `zarr` | `zarr` |
|StacEndpoint|string| Endpoint where the STAC catalog served is served. | /stac |
|DatacubeId|string| Name of the datacube to extract. | esdc |
|Variable|string| Variable to extract from the datacube | KNDVI | 
|ColormapName|string| Default colormap to use for tiles visualisation. See /colormaps.html endpoint of XCube server for available | rain | 
|Rescale|[float,float]| Minimum and maximum values for rescaling the data | [0,5] | 
|Rasterform|string, object, boolean| Interactive form configuration for visualization parameters (sliders, dropdowns). Set to `false` to disable completely, or provide a URL/Object to override the auto-generated form with a valid [eox-jsonform config](https://eox-a.github.io/EOxElements/?path=/story/elements-eox-layercontrol--layer-config). Defaults to `true` (auto-generation).|
|Attribution|string| Optional attribution string for defined data |

# Copernicus Marine Data Store WMTS

|Element|Type|Description|Example|
|---|---|---|---|
|EndPoint|string| Url to WMTS endpoint of dataset | https://wmts.marine.copernicus.eu/teroWmts/OCEANCOLOUR_ATL_BGC_L4_NRT_009_116/cmems_obs-oc_atl_bgc-plankton_nrt_l4-gapfree-multi-1km_P1D_202311|
|Name|string| Fixed to `marinedatastore` |`marinedatastore`|
|Type|string| Fixed to `WMTSCapabilities` | `WMTSCapabilities` |
|LayerId|string| WMTS Layer name | OCEANCOLOUR_ATL_BGC_L4_NRT_009_116 |
|Variable|string| Variable to extract from the datacube | KNDVI | 
|Dimensions|mapping| Mapping of key:value parameters to add to the WMTS request. Their services is adding new features often. [For latest guide, see here](https://help.marine.copernicus.eu/en/articles/6478168-how-to-use-wmts-to-visualize-data) | style: 'cmap:rainbow,range:0.03/50,noClamp,logScale' | 
|Query|mapping| Optional mapping with two allowed keys: Start and End accepting a datetime string for limitting the start and end time of collection. |Start: "2018-01-01T00:00:00Z" End: "2022-12-31T00:00:00Z" | 
|Rasterform|string, object, boolean| Interactive form configuration for visualization parameters (sliders, dropdowns). Set to `false` to disable completely, or provide a URL/Object to override the auto-generated form with a valid [eox-jsonform config](https://eox-a.github.io/EOxElements/?path=/story/elements-eox-layercontrol--layer-config). Defaults to `true` (auto-generation).|
|Attribution|string| Optional attribution string for defined data |

# rasdaman WCS

Assumes availability of WCS and WMS services under the provided endpoint.

|Element|Type|Description|
|---|---|---|
|EndPoint|string| Url to OWS endpoint, e.g. https://exampleurl.org/ows|
|Name|string| `rasdaman`|
|CoverageId|string| Identifier of WCS Coverage (datacube) to be displayed|

