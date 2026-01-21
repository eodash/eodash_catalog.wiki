Definition of projection used in eodash based on Proj4js definition - see https://epsg.io/ for getting the details for your selected projection.

|Element|Type|Description|
|---|---|---|
|name|string| Name of the projection, e.g. EPSG:3035 |
|def|string| Proj4 js definition: e.g. +proj=laea +lat_0=52 +lon_0=10 +x_0=4321000 +y_0=3210000 +ellps=GRS80 +towgs84=0,0,0,0,0,0,0 +units=m +no_defs +type=crs|
|extent|array| Optional bounding box of the projection in projected coordinates [minX, minY, maxX, maxY] - can be used to decrease the extent under which eodash operates (to limit view of areas with higher distortion than expected during reprojection)