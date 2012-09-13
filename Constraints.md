```
// set how much can be map tilted (to 2.5D view). Allowed and default is 30...90
mapView.getConstraints().setTiltRange(new Range(70, 90));

// do not allow to rotate map with two-finger touch. There is no rotation constraints by degrees, just on/off
mapView.getConstraints().setRotatable(false);

// Set allowed zoom range and bounding box. 
// Bounding box must be in layer projection units, so usually you want to use Spherical Mercator Meters there.
mapView.getConstraints().setZoomRange(new Range(10, 16));
mapView.getConstraints().setMapBounds(new Bounds(0, 0, 4000000, 4000000));
```
