Here is a RasterLayer implementation which calculates WMS request parameters for each tile, and initiates tile download task. Most tricky ones are bounding box parameters, especially if the WMS does not talk same projection as your base layer is. 

Using this as sample you can also create your own other raster tile implementations.

To add the layer to the app. Note that we set also lower tile fetch priority, so it is loaded after loading base layer tile. Also see that we have different projection for map and for the WMS, then the WMS requests are done in another projection. It can be useful in this configuration as given here: map is Spherical Mercator but WMS server uses WGS84 (EPSG:4326).

```java
  WmsLayer wmsLayer = new WmsLayer(new EPSG3857(), 0, 19, 1012, "http://kaart.maakaart.ee/service?", "", "osm", "image/png", new EPSG4326());
  wmsLayer.setFetchPriority(-5);
  mapView.getLayers().addLayer(wmsLayer);
```

You can find **WmsLayer.java** from AdvancedMap3D project: https://github.com/nutiteq/hellomap3d/blob/master/AdvancedMap3D/src/main/java/com/nutiteq/layers/raster/WmsLayer.java 

Some WMS servers may need user passwords. For Http Basic Authentication try following:
```java
   Map<String, String> authHeader = new HashMap<String,String>();
   authHeader.put("Authorization", "basic " +
         Base64.encode("myuser:mypass".getBytes(), Base64.DEFAULT));
   wmsLayer.setHttpHeaders(authHeader);
```

There is also support for GetFeatureInfo WMS request, so if server supports it then you can request extra info for clicked points from it.



![WMS GetFeatureInfo with Geoserver and HTML label](https://dl.dropboxusercontent.com/u/3573333/public_web/wms_with_getfeatureinfo_html.png)