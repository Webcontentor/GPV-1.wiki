At version 5.1 the GPV now supports tiled image layers.  Tiles draw quickly and provide a continuous map experience for your users.  They can be displayed in combination with features from your dynamic map services.  The tile sets you display can be your own, generated from ArcGIS for Server, or they can come directly from external providers such as Esri, MapBox, MapQuest or OpenStreetMap.

Your dynamic map services and tiles must fulfill two requirements in order to deploy tiled image layers in the GPV.

### Requirement: Web Mercator Projection

Your dynamic map services and all tile sets must use the WGS 84 pseudo-Mercator coordinate system, known as Web Mercator, that is now commonly used for tile-based web mapping.  It's EPSG code is **3857**; the equivalent spatial reference ID in ArcGIS is **102100**.  Other codes for this coordinate system -- 900913, 102113, 3785 -- are deprecated and should not be used.  It is defined as follows:

|Parameter|Value|
|---|:---:|
|Projection|Mercator|
|Spheroid Major Axis|6378137|
|Spheroid Minor Axis|6378137|
|Central Meridian|0|
|Origin Latitude|0|
|Scale Factor|1|
|False Easting|0|
|False Northing|0|
|Unit|meters|

More information about this coordinate system can be found at [epsg.io](https://epsg.io/3857) and [Wikipedia](https://en.wikipedia.org/wiki/Web_Mercator).

### Requirement: Google Tiling Scheme

All tile sets used as tile layers in the GPV must conform to the standard tiling scheme originally defined by Google:

* Tile images are 256 x 256 pixels.
* Zoom level 0 is a single image of the entire world between 85°N and 85°S latitudes in Web Mercator.
* Each subsequent zoom level doubles the resolution and quadruples the number of tile images (2x in both X and Y).
* Tile images are identified by zoom level, row and column (zero-based, upper left origin).  Tile image URLs can vary in format but must contain these three parameters.

When generating tiles in ArcGIS for Server Manager, select _ArcGIS Online / Bing Maps / Google Maps_ as the Tiling Scheme.  In the Scales window you may have to add scales to get all of the zoom levels you require.  The scales in that window map to zoom levels as follows:

|Scale|Zoom Level|Features|
|---:|:---:|:---:|
|591657527.591555|0|world|
|295828763.795778|1||
|147914381.897889|2||
|73957190.948944|3|continent|
|36978595.474472|4||
|18489297.737236|5|country|
|9244648.868618|6||
|4622324.434309|7|state/province|
|2311162.217155|8||
|1155581.108577|9||
|577790.554289|10||
|288895.277144|11||
|144447.638572|12|city|
|72223.819286|13||
|36111.909643|14||
|18055.954822|15|neighborhood|
|9027.977411|16||
|4513.988705|17||
|2256.994353|18||
|1128.497176|19|building|
|564.248588|20||
|282.124294|21||
|141.062147|22||

### Upgrading an Existing GPV Instance for Tiles

Follow these steps to upgrade an existing GPV instance for displaying tiled image layers.  If you have not done so already, do the steps in [[Upgrading to Version 5.1]] first.

#### 1. Switch the GPV Configuration to Web Mercator

In the [[GPVSetting]] table, your original projection settings were converted to a single Proj4 string that's now in the MapProjection setting.  The MeasureProjection setting should currently be null, which means that measurements are performed in the map's coordinate system.

To switch your GPV to Web Mercator, copy the value from MapProjection into MeasureProjection then set MapProjection to null (type Ctrl-0 into the cell in the SQL Server Management Studio table editor).  MapProjection defaults to Web Mercator when it is set to null.  With MeasureProjection set to your old projection the GPV tools will continue to return coordinates and measurements in that coordinate system.

#### 2. Check Map Services

Find the map services you have configured in the MapHost and MapService columns of the [[GPVMapTab]] table.  Put each unique MapHost URL in a browser, adding _/arcgis/rest/services_ to the end, to view its ArcGIS for Server configuration.  Click on each of your active map services and make sure that it has Web Mercator as its projection.  It should look like this:

> **Spatial Reference:** 102100  (3857) 

#### 3. Update Markup

All of the markups in your [[GPVMarkup]] table still have coordinates in your original projection so they will draw in the wrong location in Web Mercator if not corrected.  To project them to Web Mercator, run the page _UpdateMarkup.ashx_ in a browser.  It will give you a message saying whether or not it was successful.  If it did succeed there will be a setting named MarkupUpdated in your [[GPVSetting]] table which will prevent that page from running again.

Go into your GPV and verify that the markup is drawing correctly relative to your map services.  If so, it is recommended that you delete _UpdateMarkup.ashx_ and the MarkupUpdated setting in the [[GPVSetting]] table as they are no longer needed.

#### 4. Add Tile Layers

You can now add tile layers to your configuration.  As a test, add the Esri World Street Map tiles to one of your maps.  Use this SQL to define the tile group and layer (modify the table name prefix as necessary):

    insert into GPVTileGroup (TileGroupID, DisplayName) values ('EsriGroup', 'Esri Street Map')
    insert into GPVTileLayer (TileLayerID, TileGroupID, URL, Attribution, Overlay, SequenceNo) values (
        'EsriStreetMap', 'EsriGroup', 
        'http://services.arcgisonline.com/ArcGIS/rest/services/World_Street_Map/MapServer/tile/{z}/{y}/{x}',
        '© Esri', 0, 1
    )

Then connect the tile group to your map:

    insert into GPVMapTabTileGroup (MapTabID, TileGroupID, CheckInLegend, SequencNo) values (
        '<your map tab ID>', 'EsriGroup', 1, 1
    )

The Esri tiles should now display under your dynamic map service.  

### Solving Tile Display Problems

**If tiles do not appear to be drawing**, do the following:

1. Open your browser's developer tools (_Ctrl-Shift-I_ in Chrome or Firefox, _F12_ in IE or Edge) and select _Network_.
2. Pan the GPV map and watch for calls to fetch the tiles images in the Network window.
3. If the Status code for a tile call is 404 you have probably configured the URL incorrectly.  See [[GPVTileLayer]] for details.
4. If the Status code is in the 500 range the server providing the tile is probably having problems.  Try again later.
5. If the Status code is 200, your dynamic map is probably drawing with an opaque background color that hides the tiles.  In ArcMap change the background of the map to transparent and republish it as a service.

**If tiles are appearing, but they are jumbled** or are showing the wrong area (i.e., out in the ocean) you may have accidently swapped the {x} and {y} substitutions in the URL.  Reverse them and see if they draw correctly.

**If tiles from ArcGIS for Server are drawing but appear to be shifted** at some zoom levels you may not have set the scales for those levels correctly in ArcGIS for Server Manager.  Check that your scales have exactly the values in the _Requirement: Google Tiling Scheme_ section above.  Each scale should be exactly half of the scale preceding it, rounded to six decimal places. 
