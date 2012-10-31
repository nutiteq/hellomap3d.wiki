To add Vector objects you need to:
1. Create **GeometryLayer** and add it to MapView
2. Define styles for objects
3. Define objects
4. Add objects to your layer

Note that all the Geometry objects are immutable (except DynamicMarker).

## Define styles
```
        // define minimum zoom for vector style visibility. If 0, then objects are visible with any zoom.
        int minZoom = 10;

        // set styles for all 3 object types: point, line and polygon
        StyleSet<PointStyle> pointStyleSet = new StyleSet<PointStyle>();
        PointStyle pointStyle = PointStyle.builder().setBitmap(pointMarker).setSize(0.1f).setColor(Color.GREEN).build();
        pointStyleSet.setZoomStyle(minZoom,pointStyle);

        // we reuse here pointStyle for Line. This is used for line caps, useful for nicer polylines
        StyleSet<LineStyle> lineStyleSet = new StyleSet<LineStyle>();
        lineStyleSet.setZoomStyle(minZoom, LineStyle.builder().setBitmap(lineMarker).setWidth(0.1f).setColor(Color.GREEN).setPointStyle(pointStyle).build());

        PolygonStyle polygonStyle = PolygonStyle.builder().setColor(Color.BLUE).build();
        StyleSet<PolygonStyle> polygonStyleSet = new StyleSet<PolygonStyle>(null);
        polygonStyleSet.setZoomStyle(minZoom, polygonStyle);
```

## Create objects with static data
        // define 2 lines as WGS84 coordinates. 
        double[][][] lCoordss = {{{0,0},{0,51},{22,51}},{{2,2},{2,50},{24,50}}};

        // create line (polyline really) with these coordinates
        // if your line is in basemap projection coordinates, do not use conversion
        for(double[][] lCoords:lCoordss){
            ArrayList<ImmutableMapPos> lPoses =  new ArrayList<ImmutableMapPos>();
            for(double[] coord:lCoords){
                lPoses.add(this.proj.fromWgs84((float)coord[0],(float)coord[1]));
            }
            geomLayer.add(new Line(lPoses, new DefaultLabel("Line "+ (i++)), lineStyleSet, null));
        }


## Create layer and add to map
```
   GeometryLayer geomLayer = new GeometryLayer(proj);
   mapView.getLayers().addLayer(geomLayer);
```