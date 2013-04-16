The OGR Simple Features Library is a C++ open source library (and commandline tools) providing read (and sometimes write) access to a variety of vector file formats including ESRI Shapefiles, S-57, SDTS, PostGIS, Oracle Spatial, and Mapinfo mid/mif and TAB formats. Our OgrLayer.java uses it in the AdvancedMap project as NDK/JNI prebuilt library.

Usage:
```java
  // set styles for all 3 object types: point, line and polygon
  // here we use polygons only

 // some predefined constants based on your data
	       int minZoom = 10;
	       Projection proj = new EPSG3857();
	       String dbPath = Environment.getExternalStorageDirectory()+"/buildings.shp";
	       String table = "buildings"
	       int color = Color.BLUE;
 	       int maxObjects = 500;

	        StyleSet<PointStyle> pointStyleSet = new StyleSet<PointStyle>();
	        Bitmap pointMarker = UnscaledBitmapLoader.decodeResource(getResources(), R.drawable.point);
	        PointStyle pointStyle = PointStyle.builder().setBitmap(pointMarker).setSize(0.05f).setColor(color).setPickingSize(0.2f).build();
	        pointStyleSet.setZoomStyle(minZoom, pointStyle);

	        StyleSet<LineStyle> lineStyleSet = new StyleSet<LineStyle>();
	        lineStyleSet.setZoomStyle(minZoom, LineStyle.builder().setWidth(0.05f).setColor(color).build());

	        PolygonStyle polygonStyle = PolygonStyle.builder().setColor(color).build();
	        StyleSet<PolygonStyle> polygonStyleSet = new StyleSet<PolygonStyle>(null);
	        polygonStyleSet.setZoomStyle(minZoom, polygonStyle);

	        OgrLayer ogrLayer;
            try {
                ogrLayer = new OgrLayer(proj, dbPath, table,
                        maxObjects, pointStyleSet, lineStyleSet, polygonStyleSet);
                // ogrLayer.printSupportedDrivers();
                // ogrLayer.printLayerDetails(table);
                mapView.getLayers().addLayer(ogrLayer);

            } catch (IOException e) {
                Log.error(e.getLocalizedMessage());
            }
```

Usage notes:
* Do not try to show thousands of objects at once. Reasonable limit could be 500 or so, especially for complex objects like Polygons and Lines which have a lot of vertexes.
* Show vector data in higher zooms only, this also limits load of rendering
* This layer implementation does not do (yet) automatic reprojection, so source data must be in same projection as BaseMapLayer.
* For bigger datasets (tens of thousands of objects or more) make sure that it has spatial index. For example Shapefiles should have qix file, or native Shapefile index. To generate index with OGR tools use:
```
ogrinfo buildings.shp -sql "CREATE SPATIAL INDEX ON buildings"
```
* Review and customize Label creation function, currently it just lists all object attributes for debugging.
* OGR supported drivers:
```
ESRI Shapefile
MapInfo File
UK .NTF
SDTS
TIGER
S57
DGN
VRT
REC
Memory
BNA
CSV
GML
GPX
KML
GeoJSON
GMT
PCIDSK
XPlane
AVCBin
AVCE00
DXF
Geoconcept
GeoRSS
GPSTrackMaker
VFK
PGDump
GPSBabel
SUA
OpenAir
PDS
HTF
AeronavFAA
EDIGEO
SVG
Idrisi
ARCGEN
SEGUKOOA
SEGY
```