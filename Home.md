This wiki is intended to document the possible configuration options for the STAC catalog generator.
Currently the options are changing rapidly, once a stable state is reached a version should be assigned to be able to describe changes between versions.

## Catalogs:

A catalog instance can be configured by creating a yaml file in the `catalogs` folder.
The file can be configured with following parameters:
|Element|Type|Description|
|---|---|---|
|**id**|string|Identifier string used for the collection, no catalog should repeat the id used
| **title**|string| Title added to catalog file, shown by STAC clients|
| **description**|string| Description added to catalog file. Markdown may be used for rich text representation.|
| **endpoint**|string| Expected url where catalog will be deployed|
| **assets_endpoint**|string| Url base path to where locations will be deployed|
| **collections**|[string]| List of collections that will be part of the catalog, have to match file names of collections configured in the `collections` folder (without the extension)|

## Collections:

A collections can be defined by creating a yaml file in the `collections` folder.
The collection can be configured with following parameters:

|Element|Type|Description|
|---|---|---|
| **Name** | string | Identifier used for the collection, should not match any other identifier of a collection used in the same catalog. |
| **Title** | string | Title used to describe the collection |
| **EodashIdentifier** | string | Identifier that will be used within the eodash client |
| **Subtitle** | string | Possible subtitle text (currently not represented in eodash client) |
| **Description** | string | Can be either a text string (allowing markdown) or relative path (which root is taken from the `assets_endpoint` configured for the catalog) to a markdown file (with .md extension) |
| **Themes** | [string] | List of theme strings that represent the collection |
| **Tags** | [string] | List of tag strings that represent the collection |
| **Satellite** | [string] | List of satellite strings that represent the collection |
| **Sensor** | [string] | List of sensor strings that represent the collection |
| **Agency** | [string] | List of agency strings that represent the collection |
| **Image** | string | Relative path (which root is taken from the `assets_endpoint` configured for the catalog) to a preview image file|
| **Legend** | string | Relative path (which root is taken from the `assets_endpoint` configured for the catalog) to colormap legend image file |
| **Resources** | [resource] | List of `resources` provided by the collection (typically will only be one resource) |
| **Services** | [service] | List of `services` provided by the collection (typically will only be one service) |


### Resource
Currently 5 different resource types are supported:
* SentinelHub - Allows integration of dataset 
* GeoDB
* GeoDB Vector Tile
* WMS
* VEDA

Different resources require different parameters but multiple are shared, still in order to help find the required ones they are described per resource type:

#### Sentinel Hub (SH)

|Element|Type|Description|
|---|---|---|
|EndPoint|string| Url to resource endpoint, usually `https://services.sentinel-hub.com`|
|Name|string| `Sentinel Hub`|
|Type|string| Can either be `byoc` or `zarr` depending on the data type used for the collection|
|CollectionId|string| Identifier of the underlying dataset in SH (looks like a hash)|
|LayerId|string| Identifier for configured visualization (WMS) layer in SH |


#### GeoDB 

|Element|Type|Description|
|---|---|---|
|EndPoint|string| Url to GeoDB instance, usually https://xcube-geodb.brockmann-consult.de/<instance>/<instanceId>|
|Name|string| `GeoDB`|
|Database|string| Identifier of the database containing the collection in geoDB|
|CollectionId|string| Identifier of the table/collection containing the data|

#### WMS

|Element|Type|Description|
|---|---|---|
|EndPoint|string| Url to WMS endpoint|
|Name|string| `WMS`|
|Type|string| If WMS layer contains a time domain the type `Time` should be added to parse the capabilities of the service|
|LayerId|string| Identifier of WMS layer to be displayed|
|Styles|[string]| List of styles to be added to the request when visualizing the data|

#### VEDA
|Element|Type|Description|
|---|---|---|
|EndPoint|string| Url to endpoint, usually `https://staging-stac.delta-backend.com/`|
|Name|string| `VEDA`|
|CollectionId|string| Identifier of the VEDA collection to be integrated
|ColormapName|string| Name of the colormap used for visualizing the data, following are available: accent, accent_r, afmhot, afmhot_r, autumn, autumn_r, binary, binary_r, blues, blues_r, bone, bone_r, brbg, brbg_r, brg, brg_r, bugn, bugn_r, bupu, bupu_r, bwr, bwr_r, cfastie, cividis, cividis_r, cmrmap, cmrmap_r, cool, cool_r, coolwarm, coolwarm_r, copper, copper_r, cubehelix, cubehelix_r, dark2, dark2_r, flag, flag_r, gist_earth, gist_earth_r, gist_gray, gist_gray_r, gist_heat, gist_heat_r, gist_ncar, gist_ncar_r, gist_rainbow, gist_rainbow_r, gist_stern, gist_stern_r, gist_yarg, gist_yarg_r, gnbu, gnbu_r, gnuplot, gnuplot2, gnuplot2_r, gnuplot_r, gray, gray_r, greens, greens_r, greys, greys_r, hot, hot_r, hsv, hsv_r, inferno, inferno_r, jet, jet_r, magma, magma_r, nipy_spectral, nipy_spectral_r, ocean, ocean_r, oranges, oranges_r, orrd, orrd_r, paired, paired_r, pastel1, pastel1_r, pastel2, pastel2_r, pink, pink_r, piyg, piyg_r, plasma, plasma_r, prgn, prgn_r, prism, prism_r, pubu, pubu_r, pubugn, pubugn_r, puor, puor_r, purd, purd_r, purples, purples_r, rainbow, rainbow_r, rdbu, rdbu_r, rdgy, rdgy_r, rdpu, rdpu_r, rdylbu, rdylbu_r, rdylgn, rdylgn_r, reds, reds_r, rplumbo, schwarzwald, seismic, seismic_r, set1, set1_r, set2, set2_r, set3, set3_r, spectral, spectral_r, spring, spring_r, summer, summer_r, tab10, tab10_r, tab20, tab20_r, tab20b, tab20b_r, tab20c, tab20c_r, terrain, terrain_r, twilight, twilight_r, twilight_shifted, twilight_shifted_r, viridis, viridis_r, winter, winter_r, wistia, wistia_r, ylgn, ylgn_r, ylgnbu, ylgnbu_r, ylorbr, ylorbr_r, ylorrd, ylorrd_r|
|Rescale|[float,float]| Minimum and maximum values for rescaling the data |
|Bidx|int| Band index for data, usually will be 1 |

#### GeoDB Vector Tile
|Element|Type|Description|
|---|---|---|
|EndPoint|string| Url to geoserver instance endpoint, https://xcube-geodb.brockmann-consult.de/geoserver/<instance_id>/gwc/service/tms/1.0.0/|
|Name|string| `GeoDB Vector Tiles`|
|DBEndpoint|string| Url to geodb postgrest endpoint, https://xcube-geodb.brockmann-consult.de/<instance>/<instance_id>/|
|Source|string| Identifier of table containing the data to be rendered as fill color of features|
|Instance|string| GeoDB instance identifier|
|Database|string| Identifier geoDB Database identifier|
|CollectionId|string| Identifier of collection containing vector feature information of vector tiles|
|TimeKey|string|Identifier of table parameter that contains time information|
|MatchKey|string|Identifier of table parameter that will be used to match with vector tile features|
|Parameters|[string]|List of parameter identifiers which will be retrieved from the database|

### Service
Currently two services are supported, Sentinel Hub's and VEDA's Statistical API. When adding the service section the corresponding Endpoint is expected to be configured. So if VEDA's statistical service is added it can only be done if the VEDA endpoint has also been added to the configuration.

#### Statistical API (SH)
|Element|Type|Description|
|---|---|---|
|EndPoint|string| Url to endpoint, usually `https://services.sentinel-hub.com/api/v1/statistics`|
|Name|string| `Statistical API`|
|CollectionId|string| Identifier of the data collection of SH
|Script|string|Relative path (which root is taken from the `assets_endpoint` configured for the catalog) to a javascript evalscript|

#### VEDA Statistics
|Element|Type|Description|
|---|---|---|
|EndPoint|string| Url to endpoint, usually `https://services.sentinel-hub.com/api/v1/statistics`|
|Name|string| `VEDA Statistics`|

