The most important measure for data size for rendering is number of graphical primitives (points, polyline segments, polygon boundary segments) to be displayed in a given time. When you zoom to whole data extent and try to show hundreds of thousands of segments with full resolution, then it would be slow in any case; and also the resulting image would be quite useless.

## General hints
### Use spatial indexes
Make sure your dataset has 

### Avoid live processing
Pre-convert dataset to map view projection, which is usually EPSG:3857 (Google Spherical Mercator), even if SDK Spatialite and OGR layers can actually do live reprojectins which work fine for smaller datasets.

### Filter data based on zoom
Zoom-based filtering means that you should show only more relevant object classes when user has zoomed out, and more details when user zooms in. For this Nutiteq SDK provides object _StyleSet_ for Points, Markers, Polygons, where different zooms have different _Style_. If Style is null for given zoom in the styleset, then object is not visible on this zoom. Some samples:

a) Object will be shown in all zoom levels, no zoom-dependent display. Style is given in StyleSet constructor:
```java
        Bitmap pointMarker = UnscaledBitmapLoader.decodeResource(getResources(), R.drawable.point);
        PointStyle pointStyle = PointStyle.builder().setBitmap(pointMarker).setSize(0.05f).setColor(color).setPickingSize(0.2f).build();
        new StyleSet<PointStyle> pointStyleSet = new StyleSet<PointStyle>(pointStyle);
```
b) Object with same pointStyle is shown from zoom 15:
```java
        new StyleSet<PointStyle> pointStyleSet = new StyleSet<PointStyle>();
        pointStyleSet.setZoomStyle(15, pointStyle);
```

c) Object will be shown from zoom 10 to 12
```java
        new StyleSet<PointStyle> pointStyleSet = new StyleSet<PointStyle>();
        pointStyleSet.setZoomStyle(10, pointStyle);
        pointStyleSet.setZoomStyle(13, null); // reset style from zoom 13
```
### Show limited number of objects

DataSources for GIS data (OGR and Spatialite) have method _setMaxElements()_ where you should set upper limit of objects which are shown in any given time. Good number depends on object type: with Point it can be few thousands (say 5000), with polygons and polylines it depends - for complex data it should be smaller (say 1000), for simpler data bigger (say 3000). What really matters is number of object segments, but this counter does not go to this details for sake of speed. This filter takes just first given N objects (rows) from dataset, depending on data layout it could be evenly distributed pseudo-random sample, or something different.

## Point data


## Line data


## Polygon data