Nutiteq SDK 2.3 introduced data sources and deprecated most built-in specialized raster layers. Starting from SDK 2.4, most deprecated features are removed from the SDK but the old code base can be easily converted to be compatible with both 2.3 and 2.4.

## Deprecated raster layers

Pre 2.3

```java
RasterLayer layer = new TMSMapLayer(proj, minZoom, maxZoom, id, "http://tile.openstreetmap.org/", "/", ".png");
```

2.3+:

```java
RasterDataSource dataSource = new HTTPRasterDataSource(proj, minZoom, maxZoom, "http://tile.openstreetmap.org/{zoom}/{x}/{y}.png");
RasterLayer layer = new HTTPRasterLayer(dataSource, id);
layer.setPersistentCaching(true); // optional, by default all raster layers have compressed memory caching turned on and persistent caching turned off
```

If needed, TMSMapLayer class source code can be found in AdvancedLayers project.
