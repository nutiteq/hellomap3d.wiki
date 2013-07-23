See [[Editable MapView]] for general steps of editable MapView and editable layer creation.

**EditableSpatialiteLayer** has following special arguments:

* Spatialite connection: file path, table name, column
* Additional table columns to be added to userData
* Maximum number of loaded objects
* Styles for all used geometry types

This layer uses **custom SQLite native library**, not Android built-in SQLite which does not support spatial operations. Following steps are needed to install this to your project:

1. copy _libs/<architecture>/libjsqlite.so_ file from AdvancedMap3D project to your project, same folder. Usually armeabi is the only architecture you need, but there are also mips and x86 builds.
2. copy all _src/test/java/jsqlite_ .java files to your project source folder

Core code snippets - replace ALL_CAPS constants with your values:
```java
    // create stylesets. You may need just one of them
    PointStyle pointStyle = PointStyle.builder().setColor(Color.GREEN).setSize(0.2f).build();
    LineStyle lineStyle = LineStyle.builder().setWidth(0.1f).setColor(Color.BLUE).build();
    PolygonStyle polygonStyle = PolygonStyle.builder().setColor(Color.BLUE | Color.GREEN).build();

    // find out which table and geometry column to be opened - here it comes from earlier UI interaction steps
    String dbPath = "YOUR_DB_FILE_PATH";
    String tableName = "YOUR_TABLE_TO_BE_EDITED";
    String geomColumn = "YOUR_GEOMETRY_COLUMN_NAME";
    // define array of columns what you need later to be shown, usually objects have "name" column
    String[] userDataColumns = new String[]{"name"};
    // here if more than 500 objects are in given view, then these will be hidden, until user zooms in enough
    int maxObjects = 500;

    // create editable layer. 
    dbEditableLayer = new EditableSpatialiteLayer(new EPSG3857(), dbPath, tableName,
    		geomColumn, userDataColumns, maxObjects, new StyleSet<PointStyle>(pointStyle), 
    		new StyleSet<LineStyle>(lineStyle), 
    		new StyleSet<PolygonStyle>(polygonStyle), this);
    mapView.getLayers().addLayer(dbEditableLayer);

    // It is often useful to zoom map automatically to data extent
    Envelope extent = dbEditableLayer.getDataExtent();
    mapView.setBoundingBox(new Bounds(extent.minX, extent.maxY, extent.maxX, extent.minY), false);

```

See [EditableSpatialiteMapActivity.java](https://github.com/nutiteq/hellomap3d/blob/master/AdvancedMap3D/src/main/java/com/nutiteq/advancedmap/EditableSpatialiteMapActivity.java) for detailed sample