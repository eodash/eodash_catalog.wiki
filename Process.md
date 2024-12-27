
## Process

|Element|Type|Description|
|---|---|---|
|**Name**|string|**required** Name describing the process|
| **JsonForm**|string|**required** Url to the Json form definition file|
| **VegaDefinition**|string| optional: Url to VEGA Chart definition file, only needed if results are to be visualized in chart|
|**EndPoints**|[[EndPoint](#EndPoint)]| List of (API) processing Endpoints| 


## EndPoint
   
|Element|Type|Description|
|---|---|---|
|**Identifier**|string|**required** Identifier string used for EndPoint|
|**Url**|string|**required** Url to the EndPoint API|
|**Type**|string|**required** media type expected for result, e.g. `image/tiff`, `application/json`|
|**Method**|string| optional: defaults to GET, method used for query|
|**EndPoint**|string| optional: string used to identify the endpoint, e.g. `eoxhub_workspaces`|
|**Body**|string| optional: if POST method used, Url to template to be used for request body|
|**Flatstyle**|string| optional: Url to flatstyle definition that defines rendering of file on map (e.g. raster or vector results)|
