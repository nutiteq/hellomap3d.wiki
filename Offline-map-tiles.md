## Built-in data sources
Nutiteq SDK core has a few offline map layers built-in. 

### PackagedMapLayer
**PackagedMapLayer** is a raster layer that reads map tiles bundled in the app project /res/raw/ folder. It is very easy to use: just copy the map tiles to /res/raw of your application project, and add the layer like this:
```java
  PackagedMapLayer packagedMapLayer = new PackagedMapLayer(projection, 0, 4, 1313, "t", this);
  mapView.getLayers().setBaseLayer(packagedMapLayer);

```

 The tile files must follow specific naming, and there are no subfolders, see details in [PackagedMapLayer javadoc](http://nutiteq.github.com/hellomap3d/javadoc/com/nutiteq/rasterlayers/PackagedMapLayer.html).
* Maximum size of map tiles is limited by maximum APK file size limit, which is 50MB. This enables to include a few general world zoom levels (about 4 or 5). However, many lower end devices have very limited total space for apps, these users would not be happy with bigger than say 10MB APK files. This limits how much maps you can bundle.
* Here is a basic [online tool to create tile packages](http://dev.nutiteq.ee/jarmaps/). It creates zip file what you need to uncompress and put *.png files to /res/raw
* Sample data is also included in AdvancedMap3D project.

### StoredMapLayer
**StoredMapLayer** reads map tiles from device storage, from given folder, where map tiles are in MGMaps file format. See [StoredMapLayer javadoc](http://nutiteq.github.com/hellomap3d/javadoc/com/nutiteq/rasterlayers/StoredMapLayer.html) for details. You need to do following:
* Create map package: define your zoom levels, area and get set of subdirectories with map tiles as result. I suggest to bundle 64 map tiles to single file (.mgm file). My favorite tool for it is [MOBAC](http://mobac.sourceforge.net), but [in MGMaps page](http://mgmaps.com/cache/) you'll have some command-line tools for it also.
* Get tile files somehow to your device external storage. You may want to use [APK expansion files](http://developer.android.com/google/play/expansion-files.html) of Google Play store, use DropBox API or some other method. The packages can be quite large: hundreds of megabytes, and you would have thousands of files, which makes management of them a bit complex.
* Add the layer in the application (as base map here), specify folder from where to load the files:
```java
        StoredMapLayer storedMapLayer = new StoredMapLayer(projection, 256, 0,
                17, 13, "OpenStreetMap", "/mnt/sdcard/maps/");
        mapView.getLayers().setBaseLayer(storedMapLayer);
```

## AdvancedMap3D open source layers
Following layers are as source code in [AdvancedMap3D project](https://github.com/nutiteq/hellomap3d/tree/master/AdvancedMap3D)

### MBTilesMapLayer
[MBTiles](http://mapbox.com/developers/mbtiles/) support is included as source code in the AdvancedMap3D project. Usage is very similar to StoredMapLayer, the key difference is that with MBTiles uses SQLite database format, so you have just one file to be downloaded and managed. Some tools to create MBTiles packages:
* Use [MOBAC](http://mobac.sourceforge.net) to download from free sources
* [MBUtil](https://github.com/mapbox/mbutil) enables to create mbtiles from/to TMS-style tile folders
* [Tilemill](http://mapbox.com/tilemill/) is wonderful open source generator of very nice map packages, in MBTiles format

```java
        try {
            MBTilesMapLayer dbLayer = new MBTilesMapLayer(proj, 0, 19, 1113, "/sdcard/mymaps.mbtiles", this);
            mapView.getLayers().addLayer(dbLayer);
        } catch (IOException e) {
            // means usually that given .mbtiles file is not found or cannot be opened as sqlite database
            Log.error(e.getLocalizedMessage());
            e.printStackTrace();
        }

```

The MBTiles database helper [MbTilesDatabaseHelper.java](https://github.com/nutiteq/hellomap3d/blob/master/AdvancedMap3D/src/main/java/com/nutiteq/layers/raster/db/MbTilesDatabaseHelper.java) has a method getUtfGridTooltips() to get [UTFgrid](http://mapbox.com/developers/utfgrid/) data from MBTiles. This is a way to add interactive data elements to the map. See MBTileMapEventListener.java in the samples how this can be used.

### Other data sources
Following data sources can be also used as offline data sources:
* [Mapsforge map layer](Mapsforge-layer) reads and renders data in compressed vector files.
* [GDAL layer](Gdal-layer) reads many different GIS file formats, like GeoTIFF etc