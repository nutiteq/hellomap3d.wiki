Mapsforge (www.mapsforge.org) is open source vector map rendering library. Vector files take significantly less storage space than raster map tiles in e.g. MBTiles format. However, rendering quality and speed on devices is not so high as with server-side rendered images.

## Map generation
Mapsforge generates map based on same 256-pixel map tiles in EPSG:3857 as common online map sources, therefore we can use this instead of loading map tiles online. There is already implementation of Mapsforge map layer built into SDK. For using it as base map layer you need to define rendering theme/style (as xml file) and map data source (.map file). So the steps would be:

1. Copy both data .map file and theme .xml files to the **/mnt/sdcard** folder. You can just take your home country .map file from [Mapsforge FTP site](http://ftp.mapsforge.org/) and RenderTheme files from [Mapsforge repository](http://code.google.com/p/mapsforge/source/browse/#svn%2Ftrunk%2Fmapsforge-render-theme%2Fsrc%2Fmain%2Fresources%2Fosmarender). For real application you probably want to create a proper manager/downloader for these. 

2. Add [mapsforge.jar](http://code.google.com/p/mapsforge/downloads/detail?name=mapsforge-map-0.3.0-jar-with-dependencies.jar&can=2&q=) to the **libs** folder of your project

3. Add following to your code to add map layer
```
try {
  MapsforgeMapLayer baseMapLayer = new MapsforgeMapLayer(new EPSG3857(), 0, 18, 1003,
            Environment.getExternalStorageDirectory() + "/germany.map",new ExternalRenderTheme(new File(Environment.getExternalStorageDirectory() + "/osmarender.xml")));
  mapView.getLayers().setBaseLayer(baseMapLayer);

} catch (FileNotFoundException e) {
    // TODO Have proper handler here (user message perhaps) for the case if .map or .xml file is not found.
    e.printStackTrace();
}
```

4. Run your app, and make sure you are in location which is covered by the .map file. You should see map tiles rendered on the fly. It is not probably faster than online tiles, maybe even slower, but whole country map fits to your pocket.

Note that the .map files files in Mapsforge FTP site seem to be not updated, so you may want to generate your own ones from OpenStreetMap country extracts (suggested source: http://download.geofabrik.de) using osmosis plugin. Or even create your own .map file converter for your custom sources.

# Next steps
 Now you may ask that is really point of this: you can show map rendered from vector with plain MapsForge library already. Yes, but with Maps3D SDK you will get rotation and map tilting, and possibility to add 3D models and polygons. Now you can rotate the map and tilt it with two-finger gestures, but you may find that it looks a bit boring, just like map images on a flat surface. And the map is not interactive also. 

![Mapsforge map with 3D POI Markers](https://dl.dropbox.com/u/3573333/mapsforge3d-device-2012-09-17-140213.png)

 And this can be fixed: you can have layer of POI points as MarkerLayer, reading data from MapsForge database (same file you already have), also placename captions as separate TextLayer, so you have texts always horizontally. You could even load building polygons from .map file and show them as clickable Polygon3D objects with height. Will it all work in the mobile? Probably not, but you can try to optimize it and see where the limits will be.