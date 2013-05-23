AdvancedMap3D includes pre-compiled version of [Spatialite](https://www.gaia-gis.it/fossil/libspatialite/home) (version 3.0) native library.

Spatialite requires following components:

1. JNI Java wrapper for SQLite: [jsqlite package](https://github.com/nutiteq/hellomap3d/tree/master/AdvancedMap3D/src/main/java/jsqlite). Note that the API is different from Android built-in SQLite API.
2. Pre-built arm library **libproj.so**, should be in your project [libs/armeabi](https://github.com/nutiteq/hellomap3d/tree/master/AdvancedMap3D/libs/armeabi) folder. 
3. VectorLayer for Nutiteq 3D SDK: [SpatialiteLayer.java](https://github.com/nutiteq/hellomap3d/blob/master/AdvancedMap3D/src/main/java/com/nutiteq/layers/vector/SpatialiteLayer.java)
4. Database helper class: [SpatialLiteDb.java](https://github.com/nutiteq/hellomap3d/blob/master/AdvancedMap3D/src/main/java/com/nutiteq/layers/vector/SpatialLiteDb.java) opens database, requests list of table spatial metadata and enables BBOX-based queries with projection transformations if needed
5. Database file used in following sample code: [Romainan OSM dataset (284 MB)](https://www.dropbox.com/s/j4aahjo7whkzx2r/romania_sp3857.sqlite), or Italian sample database with different projection [test-2.3.sqlite (8 MB)](https://dl.dropboxusercontent.com/u/3573333/public_web/test-2.3.sqlite).

Following code shows usage of the layer, with several tables in one view:

```java
        // minimum zoom to show data
        int minZoom = 10;

        // open database connection, query metadata
        SpatialLiteDb spatialLite = new SpatialLiteDb(dbPath);
        Map<String, DBLayer> dbMetaData = spatialLite.qrySpatialLayerMetadata();

        // print spatial tables, their geometry columns
       for (String layerKey : dbMetaData.keySet()) {
            DBLayer layer = dbMetaData.get(layerKey);
            Log.debug("layer: " + layer.table + " " + layer.type + " geom:"
                    + layer.geomColumn+ " SRID:"+layer.srid);
        }

        // define styles for all 3 object types: point, line and polygon
	StyleSet<PointStyle> pointStyleSet = new StyleSet<PointStyle>();
        Bitmap pointMarker = UnscaledBitmapLoader.decodeResource(getResources(), R.drawable.point);
        PointStyle pointStyle = PointStyle.builder().setBitmap(pointMarker).setSize(0.05f).setColor(Color.BLACK).build();
	pointStyleSet.setZoomStyle(minZoom, pointStyle);

	StyleSet<LineStyle> lineStyleSet = new StyleSet<LineStyle>();
        lineStyleSet.setZoomStyle(minZoom, LineStyle.builder().setWidth(0.1f).setColor(Color.GREEN).build());

	StyleSet<LineStyle> lineStyleSetHw = new StyleSet<LineStyle>();
        lineStyleSetHw.setZoomStyle(minZoom, LineStyle.builder().setWidth(0.07f).setColor(Color.GRAY).build());

        PolygonStyle polygonStyle = PolygonStyle.builder().setColor(Color.BLUE).build();
        StyleSet<PolygonStyle> polygonStyleSet = new StyleSet<PolygonStyle>(null);
		polygonStyleSet.setZoomStyle(minZoom, polygonStyle);

        // define layers - one layer per table
        SpatialiteLayer spatialiteLayerPt = new SpatialiteLayer(proj, dbPath, "pt_tourism",
                "GEOMETRY", new String[]{"name"}, 500, pointStyleSet, null, null);

        mapView.getLayers().addLayer(spatialiteLayerPt);

        SpatialiteLayer spatialiteLayerLn = new SpatialiteLayer(proj, dbPath, "ln_railway",
                "GEOMETRY", new String[]{"sub_type"}, 500, null, lineStyleSet, null);

        mapView.getLayers().addLayer(spatialiteLayerLn);

        SpatialiteLayer spatialiteLayerHw = new SpatialiteLayer(proj, dbPath, "ln_highway",
               "GEOMETRY", new String[]{"name"}, 500, null, lineStyleSetHw, null);

        mapView.getLayers().addLayer(spatialiteLayerHw);

        SpatialiteLayer spatialiteLayerPoly = new SpatialiteLayer(proj, dbPath, "pg_boundary",
                "GEOMETRY", new String[]{"name"}, 500, null, null, polygonStyleSet);

        // define pixels and screen width for automatic polygon/line simplification in database level
        spatialiteLayerPoly.setAutoSimplify(2,screenWidth);

        mapView.getLayers().addLayer(spatialiteLayerPoly);

```

<img src="https://dl.dropboxusercontent.com/u/3573333/public_web/spatialite-romaniaosm.png" alt="Drawing" height="600px"/> &nbsp;
<img src="https://dl.dropboxusercontent.com/u/3573333/public_web/spatialite-italydata-3d.png" alt="Drawing" height="600px"/>