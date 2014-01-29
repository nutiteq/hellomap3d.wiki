Nutiteq SDK **does not do automatic reconfiguration** based on device screen size and display density, so with new "full HD" / XXHDPI screen you may see too small texts. 

## Map tile adjustment

Many tile sources is that their texts and other styles are designed based on web usage, and do not support higher resolution tiles. Desktop DPI is much lower than mobile device, so the texts are too small. So if you show the tiles with 1:1 pixels (as Nutiteq SDK by default also does) then you may see get something like (click on image to see full screenshot):

<a href="https://dl.dropboxusercontent.com/u/3573333/public_web/noadjustmap.png">
![Default map with XXHDPI device](https://dl.dropboxusercontent.com/u/3573333/public_web/noadjustmap%20copy.png)
</a>

There are two ways to solve this problem: using special tiles, or rescale existing tiles.

### Use special "high-resolution" tiles

Some tile sources support "high resolution" or "retina" tile versions, which look nicer in most smartphones (except LDPI), so we suggest to use these. Note that the actual resolution of the tiles is still technically the same: they are 256x256 pixels, but they have larger styles (especially texts) to be better rendered with higher DPI screen.

a) **MapBox tiles** can be configured for 2x tiles in map settings. Nutiteq account has variations for "normal" and "retina" tiles for both Streets and Satellite tilesets, so you just use different map ID:
* `nutiteq.map-78tlnlmb` - Satellite retina
* `nutiteq.map-f0sfyluv` - Satellite non-retina
* `nutiteq.map-aasha5ru` - Streets retina
* `nutiteq.map-j6a1wkx0` - Streets non-retina

```java
    // MapBox Streets for Retina
    mapView.getLayers().setBaseLayer(new TMSMapLayer(proj, 0, 19, 123,
        "http://api.tiles.mapbox.com/v3/nutiteq.map-aasha5ru/", "/", ".png"));
```

Non-retina vs retina tiles with MapBox Satellite:

![Non-retina MapBox Satellite](https://dl.dropboxusercontent.com/u/3573333/public_web/mapbox_satellite_noretina.png)  &nbsp; ![Retina MapBox Satellite](https://dl.dropboxusercontent.com/u/3573333/public_web/mapbox_satellite_retina.png)


See **AdvancedMapActivity.java** in AdvancedMap for code sample.

b) **CloudMade tiles** have also variation for high DPI devices, with string `@2x` after style ID. So the code which detects DPI and uses 2x tiles for any device with at least MEDIUM DPI:

```java
	// use special style for high-density devices
	DisplayMetrics metrics = new DisplayMetrics();
	getWindowManager().getDefaultDisplay().getMetrics(metrics);
	String cloudMadeStyle = "997";

	if(metrics.densityDpi >= DisplayMetrics.DENSITY_MEDIUM){
	    cloudMadeStyle  += "@2x";
	}
		
        TMSMapLayer mapLayer = new TMSMapLayer(new EPSG3857(), 0, 19, 321,
                "http://b.tile.cloudmade.com/"+CLOUDMADE_KEY+"/"+cloudMadeStyle+"/256/", "/", ".png");
        mapView.getLayers().setBaseLayer(mapLayer);
```

See **CloudMadeRoutingActivity.java** in AdvancedMap for code sample.


### Use "digital zoom"
Sometimes you do not have higher DPI tiles available, e.g. with MapQuest tiles. For this case Nutiteq SDK has special method _mapView.getOptions().setTileZoomLevelBias()_ to enforce loading lower zoom (therefore lower resolution) tiles. This looks like tiles are "digitally zoomed" or rescaled 2x. You can turn it on with following code:
```java
    DisplayMetrics metrics = new DisplayMetrics();
    getWindowManager().getDefaultDisplay().getMetrics(metrics);
    float dpi = metrics.densityDpi;

    // you may want to adjust multipliers based on your tile source
    // default adjustment is 0.0, use -1.0 to get tiles from 1 zoom level down, 1.0 for one zoom up.
    // following is equal to  -log2(dpi / Base_DPI). For Base we use HIGH as it seems to give good results
    float adjustment = (float) - (Math.log(dpi / DisplayMetrics.DENSITY_HIGH) / Math.log(2));
    Log.debug("adjust DPI = "+dpi+" as zoom adjustment = "+adjustment);
    mapView.getOptions().setTileZoomLevelBias(adjustment);
```
Result:

<a href="https://dl.dropboxusercontent.com/u/3573333/public_web/dpiadjustmap.png">
![DPI adjusted map](https://dl.dropboxusercontent.com/u/3573333/public_web/dpiadjustmap%20copy.png)
</a>

## DefaultLabel text size adjustment

If you use DefaultLabels, then you have similar problem, texts are quite hard to read:

![Label without DPI adjustment](https://dl.dropboxusercontent.com/u/3573333/public_web/nodpilabel.png)

There are two elements in this label: title and description. You should set increased font size for both:

```java
 // get relative scale from Activity
 final float scale = getResources().getDisplayMetrics().density;
 // style for marker labels
   LabelStyle labelStyle = LabelStyle.builder()
                       .setBackgroundColor(Color.BLACK)
                       .setTitleColor(Color.WHITE)
                       .setEdgePadding((int) (12 * scale))
                       .setLinePadding((int) (12 * scale)) // not used here
                       .setTipSize((int) (15 * scale))
                       .setTitleFont(Typeface.create("Arial", Typeface.BOLD), 19 * scale)
                       .setDescriptionFont(Typeface.create("Arial", Typeface.NORMAL), 17 * scale) 
                       .build();
        
   Label markerLabel = new DefaultLabel("San Francisco", "Here is a marker", labelStyle);

  // ... now create Marker with the markerLabel
```

In your case you may want to adjust the size based on real DPI, or use sample [from this stackoverflow question](http://stackoverflow.com/questions/3061930/how-to-set-unit-for-paint-settextsize), knowing that setTextSize is used from Paint.

The result:

![adjusted font in Label](https://dl.dropboxusercontent.com/u/3573333/public_web/dpilabel.png)

## Text sizes

For vector texts on map there is simply texts size parameter _TextStyle.setSize(),_ so you may want to adjust it based on DPI.
```java
 // get relative scale from Activity
 final float scale = getResources().getDisplayMetrics().density;
 // style for marker labels
        TextStyle textStyle = TextStyle.builder()
            .setSize((int) (16 * scale))
            .setOffset2DY(0.2f).setColor(Color.BLACK)
            .build();
  // ... now you can create Text with the textStyle
```


## Marker sizes

To set Marker size use _MarkerStyle.setSize()_ parameter, but this size is in OpenGL units, not in pixels, and therefore generally **no Marker size adjustment is needed** for different resolution screens, something between 0.5 and 1.0 should work fine always. You may want to adjust this size based on physical screen size, not DPI, so it is smaller on small screens where too big screen portion would be taken otherwise.

Use higher resolution images, at least 64x64 pixels, so it looks good on XXHDPI screen also. We suggest to use **UnscaledBitmapLoader.decodeResource()** method, as in code samples to avoid Android builder to downscale the image. Put the image to _drawable_ folder, without density selection.