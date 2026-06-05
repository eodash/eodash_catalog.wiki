
In addition to the indicator/collection layers, it is possible to define base and overlay layers as default for the catalog.
This is defined globally for all the collections/indicators of the catalog, and can then be overwritten by any individual indicator/collection.

### Layer definition
Two yaml files can be created to list either base layers or overlays to be included. They contain a plain list of layer definitions which expect following parameters:

|Element|Type|Description|
|-------|----|-----------|
|id|string|**required**: Unique identifier on catalog level |
|name|string|recommended: Descriptive name to be shown on user interface |
|url|string|**required**: URL of service endpoint of data |
|Attribution|string(html)|recommended: Text to be shown as attribution information for the layer, can include HTML elements|
|visible|boolean|(true/false) defaults to true: for baselayers only one should be set to true, rest to false|
|protocol|string|**required**: protocol used for accessing the endpoint defined by url, can be one of `xyz`, `wms`, `wmts`, `vector-tile`, `mapbox-style-document`|
|Style|string|Optional Url to style open layer flat style file used for rendering resource|
|idProperty|string| Optional Used for vectortile source to pass through an [idProperty MVT](https://openlayers.org/en/latest/apidoc/module-ol_format_MVT-MVT.html) value |
|layers|[string]| Optional Names of layers to read from vector tile layer - see [layers MVT](https://openlayers.org/en/latest/apidoc/module-ol_format_MVT-MVT.html) |
|applyOptions|object| Optional applyOptions to pass to the ol-mapbox-style [apply function](https://openlayers.org/ol-mapbox-style/functions/apply.html) |
| Colorlegend | [[Colorlegend](Colorlegend)] | `Colorlegend` object that describes how the colorlegend should be displayed |
|DataProjection|[Projection](Projection)| Projection in which the resource is provided|
|Rasterform|string, object, boolean| Interactive form configuration for visualization parameters (sliders, dropdowns). Set to `false` to disable completely, or provide a URL/Object to override the auto-generated form. Defaults to `true` (auto-generation).|


### Catalog integration
In order to include the defined default base and overlay layers for the catalog, following parameters need to be set in the catalog configuration:
|Element|Type|Description|
|-------|----|-----------|
|default_base_layers|string|relative path to baselayer definition file
|default_overlay_layers|string|relative path to overlay definition file

### Indicator level overwrite
On the indicator/collection definition 
|Element|Type|Description|
|-------|----|-----------|
|BaseLayers| [layer definition](#layer-defintion)[] | base layer definition list
|OverlayLayers| [layer definition](#layer-defintion)[] | overlay layer definition list



