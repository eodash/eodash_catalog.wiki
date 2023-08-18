This wiki is intended to document the possible configuration options for the STAC catalog generator.
Currently the options are changing rapidly, once a stable state is reached a version should be assigned to be able to describe changes between versions.

# Catalog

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

# Collection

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
| **Resources** | [[resource](Resource)] | List of `resources` provided by the collection (typically will only be one resource) |
| **Services** | [service] | List of `services` provided by the collection (typically will only be one service) |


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

