HelloMap includes a layer [Polygon3DOSMLayer](https://github.com/nutiteq/hellomap3d/blob/master/AdvancedMap3D/src/main/java/com/nutiteq/layers/vector/Polygon3DOSMLayer.java) which downloads OpenStreetMap buildings in 3D from a server. It is very basic 3D: it takes height value of buildings which have it set, and uses some average height for all the other buildings. 

**Update 21.06.13**: all the popular [OSM Simple 3D Building roof shape and color tags](http://wiki.openstreetmap.org/wiki/Simple3DBuildings) are added to the same layer code. OSM does not have texture information, so this will be more distant future.

Application code:
```java
        // OSM 3D building layer, visible from zoom 15
        Polygon3DStyle polygon3DStyle = Polygon3DStyle.builder().setColor(Color.BLACK | 0x40ffffff).build();
        StyleSet<Polygon3DStyle> polygon3DStyleSet = new StyleSet<Polygon3DStyle>(null);
        polygon3DStyleSet.setZoomStyle(15, polygon3DStyle);

        Polygon3DOSMLayer osm3dLayer = new Polygon3DOSMLayer(new EPSG3857(), 0.500f, 200, polygon3DStyleSet);
        mapView.getLayers().addLayer(osm3dLayer);
```
![OSM in Coburg, Germany](https://dl.dropboxusercontent.com/u/3573333/public_web/building3droofshapes_coburg.png)

![OSM in San Francisco](https://dl.dropboxusercontent.com/u/3573333/public_web/building3droofshapes_sf.png)

![OSM 3D Petronas towers](https://dl.dropboxusercontent.com/u/3573333/public_web/osm3d_petronas.png)