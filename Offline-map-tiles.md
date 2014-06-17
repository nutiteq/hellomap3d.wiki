## Built-in data sources
Nutiteq SDK core has a few offline map data sources built-in. DataSource describes from where map image tiles are loaded and it is given as constructor parameter to RasterLayer.

### PackagedMapLayer
**PackagedMapLayer** is a raster layer that reads map tiles bundled in the app project /res/raw/ folder. It is very easy to use: just copy the map tiles to /res/raw of your application project, and add the layer like this:
```java
  RasterDataSource dataSource = new PackagedRasterDataSource(new EPSG3857(), 0, 3, "t{zoom}_{x}_{y}", getApplicationContext());
  RasterLayer packagedMapLayer = new RasterLayer(dataSource, 16);
  mapView.getLayers().setBaseLayer(packagedMapLayer);

```

 The tile files must follow specific naming, and there are no subfolders, see details in [PackagedMapLayer javadoc](http://nutiteq.github.com/hellomap3d/javadoc/com/nutiteq/rasterlayers/PackagedMapLayer.html).
* Maximum size of map tiles is limited by maximum APK file size limit, which is 50MB. This enables to include a few general world zoom levels (about 4 or 5). However, many lower end devices have very limited total space for apps, these users would not be happy with bigger than say 10MB APK files. This limits how much maps you can bundle.
* Here is a basic [online tool to create tile packages](http://dev.nutiteq.ee/jarmaps/). It creates zip file what you need to uncompress and put *.png files to /res/raw
* Sample data is also included in AdvancedMap3D project.

## AdvancedLayers open source layers
Following layers are as source code in separate [AdvancedLayers project](https://nutiteq.github.io/advancedlayers). Include this to your project to use them - see readme in the project.

### MBTiles Layer
[MBTiles](http://mapbox.com/developers/mbtiles/) support is included as source code in the AdvancedLayers project. MBTiles uses SQLite database format, so you have just one file to be downloaded and managed. Some tools to create MBTiles packages:
* Use [MOBAC](http://mobac.sourceforge.net) to download from free sources
* [MBUtil](https://github.com/mapbox/mbutil) enables to create mbtiles from/to TMS-style tile folders
* [TileMill](http://mapbox.com/tilemill/) is wonderful open source generator of very nice map packages, in MBTiles format. It enables to add interaction with UTFGrid tooltips.
* [MapTiler](http://www.maptiler.com/) is nice utility for Mac, well worth a couple of bucks to support the developer
* [Portable Basemap Server](https://geopbs.codeplex.com/) - free utility for Windows, loads data not only from various commercial servers and custom sources, but also from ESRI formats. Works mainly as WMTS server, but can create MBTiles as extra feature.

Following code assumes that you already have MBTiles file in your external storage. There are several ways to get it there:

* Download it from your own online server as per user request or automatically with app start, perhaps using Download Manager.
* Use Application Expansion File, so the file is hosted by by Play Store. [See official info](https://developer.android.com/google/play/expansion-files.html). You get free hosting, but less flexibility compared to plain http server or CDN.
* Add the file to APK **assets** folder. You cannot open MBTiles (sqlite file) from APK directly, so you must copy it with first application start. [See code sample](http://stackoverflow.com/a/23864784/391594) . The limit is max size of APK (50 MB).


```java
        try {
            MBTilesRasterDataSource dataSource = new MBTilesRasterDataSource(new EPSG3857(), 0, 19, "/sdcard/mymaps.mbtiles", false, this);
            RasterLayer mbLayer = new RasterLayer(dataSource, file.hashCode());
            mapView.getLayers().addLayer(mbLayer);
        } catch (IOException e) {
            // means usually that given .mbtiles file is not found or cannot be opened as sqlite database
            Log.error(e.getLocalizedMessage());
            e.printStackTrace();
        }

```
See **MBTilesMapActivity.java** in AdvancedMap3D project to see how interaction using UTFGrid can be created.

### MGM format StoredMapDataSource
StoredMapDataSource (former StoredMapLayer) reads map tiles from device storage, from given folder, where map tiles are in MGMaps file format. See [StoredMapDataSource javadoc](http://nutiteq.github.io/advancedlayers/apidocs/com/nutiteq/datasources/raster/StoredRasterDataSource.html) for details. You need to do following:
* Create map package: define your zoom levels, area and get set of subdirectories with map tiles as result. I suggest to bundle 64 map tiles to single file (.mgm file). My favorite tool for it is [MOBAC](http://mobac.sourceforge.net), but [in MGMaps page](http://mgmaps.com/cache/) you'll have some command-line tools for it also.
* Get tile files somehow to your device external storage. You may want to use [APK expansion files](http://developer.android.com/google/play/expansion-files.html) of Google Play store, use DropBox API or some other method. The packages can be quite large: hundreds of megabytes, and you would have thousands of files, which makes management of them a bit complex.
* Add the layer in the application (as base map here), specify folder from where to load the files:
```java
        StoredRasterDataSource dataSource = new StoredRasterDataSource(new EPSG3857(), 256, 0, 17, "OpenStreetMap", "/mnt/sdcard/maps/");
        RasterLayer storedMapLayer = new RasterLayer(dataSource, 135);
        mapView.getLayers().setBaseLayer(storedMapLayer);
```

### Other data sources
Following data sources can be also used as offline data sources:
* [Mapsforge map layer](Mapsforge-layer) reads and renders data in compressed vector files.
* [GDAL layer](Gdal-layer) reads many different GIS file formats, like GeoTIFF etc