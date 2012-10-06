Simple map object labels are essentially bitmaps. You can detect click on them, and draw inside whatever you need, but this is it. If you need more complex data, maybe multiple buttons in the object label, then you can use Android standard Layout tools for it. Here is a basic sample

1. Use RelativeLayout for your map view. This gives you possibility to add other views to any location on top of map.
So my main.xml would be:
```
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    android:id="@+id/mainView"
    >
<com.nutiteq.MapView
     android:id="@+id/mapView"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    />
</RelativeLayout>
```

2. Add a view to this layout, I use here WebView which can have HTML. It is nested to another RelativeLayout, so you can position it freely on screen:
```
<?xml version="1.0" encoding="utf-8"?>
<RelativeLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="fill_parent"
    android:layout_height="fill_parent"
    android:id="@+id/mainView"
    >
<com.nutiteq.MapView
	android:id="@+id/mapView"
    android:layout_width="fill_parent" 
    android:layout_height="fill_parent" 
    />
<RelativeLayout
    android:layout_width="320dp"
    android:layout_height="300dp"
    android:layout_alignParentLeft="true"
    android:layout_alignParentTop="true"
    android:layout_marginLeft="15dp"
    android:layout_marginTop="15dp" >
    <WebView
        android:id="@+id/webView1"
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:layout_alignParentLeft="true"
        android:layout_alignParentTop="true"
/>
</RelativeLayout>
</RelativeLayout>
```

3. To have nice sample I created a **Wikipedia place layer**, which uses Geonames Wikipedia web service. It fetches data based on BBOX, using two classes:
* [WikipediaLayer.java](https://gist.github.com/3845668)
* [WikipediaTask.java](https://gist.github.com/3845673) 

4. Add the layer to map, define nice markers. 
Remember to add also some image (I use Wikipedia logo) as **wikipedia_logo.png** file to res/drawable
```
        Bitmap wikiMarker = UnscaledBitmapLoader.decodeResource(getResources(), R.drawable.wikipedia_logo);
        MarkerStyle wikiStyle = MarkerStyle.builder().setBitmap(wikiMarker).setColor(Color.WHITE).setSize(0.2f).build();

        StyleSet<MarkerStyle> wikiStyleSet= new StyleSet<MarkerStyle>(wikiStyle);
        WikipediaLayer wikipediaLayer = new WikipediaLayer(this.proj,wikiStyleSet);
        mapView.getLayers().addLayer(wikipediaLayer);
```

5. 