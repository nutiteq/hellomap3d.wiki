Nutiteq SDK **does not do automatic reconfiguration** based on device screen size and display density, so with new "full HD" / XXHDPI screen you may see too small texts. 

### Map tile adjustment

Most tile sources is that their texts and other styles are designed based on web usage, and desktop DPI is much lower than mobile device. So if you show the tiles with 1:1 pixels (as Nutiteq SDK by default also does) then you may see get something like (click on image to see full screenshot):

<a href="https://dl.dropboxusercontent.com/u/3573333/public_web/noadjustmap.png">
![Default map with XXHDPI device](https://dl.dropboxusercontent.com/u/3573333/public_web/noadjustmap%20copy.png)
</a>

Nutiteq SDK has special method _mapView.getOptions().setTileZoomLevelBias()_ to enforce loading lower zoom (therefore lower resolution) tiles, but you need to turn it on with following code:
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


### DefaultLabel text size adjustment

If you use DefaultLabels, then you have similar problem, texts are quite hard to read:

![Label without DPI adjustment](https://dl.dropboxusercontent.com/u/3573333/public_web/nodpilabel.png)

There are two elements in this label: title and description. You should set increased font size for both:

```java
   LabelStyle labelStyle = 
      LabelStyle.builder()
             .setEdgePadding(24)
             .setLinePadding(12)
             .setTitleFont(Typeface.create("Arial", Typeface.BOLD), 32)
             .setDescriptionFont(Typeface.create("Arial", Typeface.NORMAL), 32)
             .build();
        
   Label markerLabel = new DefaultLabel("San Francisco", "Here is a marker", labelStyle);

  // ... now crete Marker with the markerLabel
```

In your case you may want to adjust the size based on real DPI, or use sample [from this stackoverflow question](http://stackoverflow.com/questions/3061930/how-to-set-unit-for-paint-settextsize), knowing that setTextSize is used from Paint.

The result:

![adjusted font in Label](https://dl.dropboxusercontent.com/u/3573333/public_web/dpilabel.png)

### Text sizes

For vector texts on map there is simply texts size parameter _TextStyle.setSize(),_ so you may want to adjust it based on DPI.

### Marker sizes

To set Marker size use _MarkerStyle.setSize()_ parameter. This size is in OpenGL units, not in pixels, and one size should remain quite same for different resolution screens, something between 0.5 and 1.0 should work fine. You may want to adjust this size based on physical screen size, not DPI, so it is smaller on small screens where too big screen portion would be taken otherwise.

Use higher resolution images, at least 64x64 pixels, so it looks good on XXHDPI screen also. We suggest to use **UnscaledBitmapLoader.decodeResource()** method, as in code samples to avoid Android builder to downscale the image. Put the image to _drawable_ folder, without density selection.
