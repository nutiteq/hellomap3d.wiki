If you add several map layers, so their zoom range (defined with minZoom and maxZoom parameters) do not overlap, then you have different map sources for different zooms as one seamless base map. In the following example you have bundled map data (in apk package) in first 4 zooms, and online tile source map afterwards.
1. Map tiles are in /res/raw folder, with t_ZOOM_X_Y.png pattern
2. Code to activate layers

```java
  // set basemap with zoom range 5 to 18
  TMSMapLayer mapLayer = new TMSMapLayer(new EPSG3857(), 5, 18, 0,
    "http://otile1.mqcdn.com/tiles/1.0.0/osm/", "/", ".png");
  mapView.getLayers().setBaseLayer(mapLayer);

  // set overlay with zoom range 0 to 4
  PackagedMapLayer packagedMapLayer = new PackagedMapLayer(mapLayer.getProjection(), 0, 4, 13, "t", this);
  mapView.getLayers().addLayer(packagedMapLayer);

```

Here packagedMapLayer could be baseLayer and TMSMapLayer overlay, it would not make difference.