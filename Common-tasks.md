
A lot of of more advanced samples and map data layers are in AdvancedMap3D application, which is also in the same GIT repository as simple HelloMap.

* [[BasicMarker|Add a clickable marker to map]] - Add a clickable marker to map
* [[BasicEvents|Listen and handle map events]] - Get clicks on objects, map movement and drawings
* [[GPSAnimation|Show animated GPS location]] - Show animated GPS location, size depends on accuracy
* [[BasicConfiguration|Set MapView options]] - caching and other options for smoother UX
* [[HandleFlip|Handle device orientation change]], so map view is not reset
* Setting [[Constraints]] to map manipulation (zoom, area, tilt, rotation)
* [[Different device resolutions]] - how to handle huge variation of DPI on Android
* [[VectorObjects]] - Add lines, polygons and points to map
* [[Animated marker]] - animate markers, or any other objects on map
* [[Map calculations]] - screen to geo, geo to screen etc
* Take look to JavaDoc package found in root of sample application project. Check out MapView methods first of all, then Options and different Geometries which require Style definitions.
* [[Upgrading from Nutiteq MGMaps SDK 1.x|Upgrade-from-SDK-1x]]

## 3D specific
* [[Polygon3D is simplest object to get started with 3D world|Polygons-with-3D-height]]
* [[Globe renderer]]
* [[NMLModelDbLayer enables to include KMZ/Collada models to map|NML-3D-Models-map-layer]]
* [[OpenStreetMap buildings in 3D|Online-OSM-3D-buildings]]
* [[Stereo display mode]] for HTC and LG Real3D screens
* [[Single manipulatable 3D model on map]] load and show a small car
 
## Map Layers
* [[Tile Sources]] - select base map, streets or satellites based on terms and needs
* [[CustomMarkerLayer|Custom Vector layer with Markers]] - sample custom layer with Marker objects. Data is loaded on-line, based on tiles (so it is cacheable in both server and client side).
* [[WMS map layer]] - useful for GIS people. It requests WMS map by tiles, so you can have server-side caching in addition to client caching (which is done for tiles anyway).
* [[Mapsforge layer]] - use [Mapsforge](http://code.google.com/p/mapsforge/) open source library to generate maps from offline vector data.
* [[GDAL layer]] - use [GDAL library](http://www.gdal.org/) to read raster data from wide range of different data formats (e.g. GeoTIFF, BSB etc)
* [[OGR layer]] - use [OGR library](http://www.gdal.org/ogr/) to read vector data from variety of file formats like ESRI Shapefiles, S-57, SDTS, Mapinfo mid/mif and TAB
* [[Spatialite layer]] - SQLite-based offline data storage
* [[Combined tile sources]] - combination of offline (packaged) map and online tiles
* [[Offline map tiles]] - how to use offline maps with MBTiles, and other built-in source options
* [[MapBox layer]] uses [MapBox](http://mapbox.com/) tiles with UTFGrid tooltips and legend
* [[CartoDB layer]] uses [CartoDB](http://cartodb.com/) server API
* Short overview of [[AdvancedLayers|other included layers]] 

## Routing
* [[Online routing]] using MapQuest Open API or CloudMade Routing API backends
* [[Offline routing]] using Graphhopper open source library
* [[Drive time regions]] layer using Graphhopper service

## Geocoding
* [[Online geocoding]] 


## Labels
* [[Custom Label]] - how to customise label balloons
* [[Use View for Label]] - how to add view to map which looks like a balloon label.

## Editing
* [[Editable MapView]] - how to create editable layers for vector editing. See this first.
  *  [[Editable CartoDB Layer]]  - specifics for CartoDB online editing
  *  [[Editable Spatialite Layer]] - specifics for Spatialite offline editing

## General notes
* All resource images should be prepared as square with size of power of 2 to be compatible with maximum number of devices: 8x8, 16x16,32x32 etc. Some functions do fix (resize) the image automatically, but not all (yet).
* Testing with emulator. To run the app you need latest (4.x) emulator ABI, and make sure that "GPU Emulation" feature is turned on (it is off by default). Note that Android Emulator still does not support multi-touch gestures, so we suggest to use real device for testing.
* To turn on SDK logging add these lines to beginning of your onCreate():
```java
        Log.enableAll();
        Log.setTag("mymapapp");
```
