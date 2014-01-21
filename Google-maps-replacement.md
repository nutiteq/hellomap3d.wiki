Following are steps made for an app which uses Google Map v2 Maps with Fragment to Nutiteq SDK. Map functionality is:
 - show interactive background map
 - show user (GPS) location on map
 - show bus stops as points on map
 - select bus stop, show tooltip with stop name
 - show selected bus route as line on map
 - filter stops for selected route

Additional features provided by Nutiteq SDK:
 - offline map source: users will have city map bundled with application and app does not require online connection for basic use. This is important for the target group: public transportation users.

## Steps

The application had map functionality in own class, MapFragment.java

Nutiteq SDK does not provide compatibility layer to Google Maps API, and some principles are a bit different, so there is no plug-and-play replacement. However, several things are simpler

**1. Remove imports to Google Maps**
 - remove imports from java file, all import com.google.android.gms.maps...
 - this will start to show all lines which need to be changed as errors in your IDE

**2. Clean up Manifest file**
 - remove Google Maps references from AndroidManifest.xml file, no need to add anything about Nutiteq there. Minimum is Internet permission.
 - then your app will be installable to Android devices without Google Maps / Google Services.

**3. Remove extending SupportMapFragment (or MapActivity)**
 - Nutiteq SDK does not require you to extend specific Fragment or Activity, you can just base on general Activity of Fragment, or use your own base class. Nutiteq MapView is like just any view, can work in more or less any context.
 - In this case we replace "extends SupportMapFragment" with "extends Fragment".



**4. Adding Markers to map.** This does not require any bigger structural changes, just method signatures and parameters are different.

a) Google code has a lot of default values, so the code will be shorter:

```java
       MarkerOptions options = new MarkerOptions();
       options.anchor(0.5f, 0.5f).title("London").snippet("Textual data").position(new LatLng(57.2, -0.1)).icon(BitmapDescriptorFactory.fromResource(R.drawable.ic_city)).draggable(false);
       Marker marker = getMap().addMarker(options); 

       // make the added Marker InfoWindow popup visible
       marker.showInfoWindow(); 
```

b) Nutiteq SDK, with samples how to customize styles:

```java
        // add a layer for Markers, do only once during map initialization
        MarkerLayer markerLayer = new MarkerLayer(mapView.getLayers().getBaseProjection());
        mapView.getLayers().addLayer(markerLayer);

        // define style for Marker. Here one style for all Markers, so need to do only once
        MarkerStyle markerStyle = MarkerStyle.builder().setSize(0.5f).setBitmap(
            UnscaledBitmapLoader.decodeResource(getResources(), R.drawable.ic_city)
          ).build();

        // style for marker labels, scale it based on device DPI, and recolor to be similar to Google default black
        final float scale = getResources().getDisplayMetrics().density;
        labelStyle =
                LabelStyle.builder()
                       .setBackgroundColor(Color.BLACK)
                       .setTitleColor(Color.WHITE)
                       .setEdgePadding((int) (12 * scale))
                       .setLinePadding((int) (12 * scale)) 
                       .setTipSize((int) (15 * scale))
                       .setTitleFont(Typeface.create("Arial", Typeface.BOLD), 19 * scale)
                       .setDescriptionFont(Typeface.create("Arial", Typeface.NORMAL), 17 * scale) // not used here
                       .build();
 
        // following for each added markers:

        // define location in real layer projection. NB! coordinates are here X and Y, which are swapped from to Google lat,long order
        MapPos pos = mapView.getLayers().getBaseProjection().fromWgs84(-0.1f, 57.2f);


        // define Label, which is same as InfoWindow in Google terms
        // second line string can be null, or multi-line

        DefaultLabel label = new DefaultLabel("London", "This is a city", labelStyle);

        // create marker and add to map
        Marker marker = new Marker(pos, label, markerStyle, "Any Object as extra data, can be String or null");
        markerLayer.add(marker);

       // finally open Label for one of the markers, for this the Marker has to be selected. Do this for one Marker only:
       mapView.selectVectorElement(marker); 
```



**5. Adding Line to map**

 similar to markers


**6. Map event listeners:** touches and map movements
 - This is most complex part, the only place where you need a bit structural changes. Nutiteq SDK MapListener is not Interface, it is Abstract Class, so you cannot implement it, and you have to extend this.
 - In our sample case MapFragment itself was implementing MapListeners (GoogleMap.OnMarkerClickListener etc). As MapFragment extends Fragment, then it cannot extend Nutiteq MapListener and we need to use separate class MapEventListener (which extends MapListener). It can a private class, inside same .java file.
 - If your new listener is separate public Class, then you do not have direct access to the class members, as you would have with interface implementation. Passing needed members (including Fragment itself) as constructor parameters would be standard way. If it is nested class, then you can use fully qualified name: MapFragment.this.variableName instead of just variableName as you would have with Interface implementation.

Example:
a) Map Marker click event listener with Google maps:

```java
public class MapFragment extends SupportMapFragment implements GoogleMap.OnMarkerClickListener {
… 
        map.setOnMarkerClickListener(this); 
…

    @Override
    public boolean onMarkerClick(Marker marker) {
        // do something with clicked Marker
        ...
        return false;
    }
```

b) Corresponding Map Marker event listener with Nutiteq SDK:

```java
public class MapFragment extends Fragment{ 

…
        // Add map event listener
        MyMapEventListener mapListener = new MyMapEventListener();
        mapView.getOptions().setMapListener(mapListener);
…
      // implement map event listener as nested class in same MapFragment
    class MyMapEventListener extends MapListener {

        public MyMapEventListener() {
        }

        @Override
        public void onVectorElementClicked(VectorElement vectorElement, double x, double y, boolean longClick) {
           // vectorElement - clicked object, could be Marker, Point etc
           // x, y - point on where click was done. Same as vectorElement location for Points and Markers, useful for Line and Polygon
           // longClick - false if short click, true if touch lasts more than 400ms

            if(vectorElement instanceof Marker){
                  // do something specific to Marker
            }
           
        }

  } // end class MyMapEventListener

} // end of MapFragment
```
