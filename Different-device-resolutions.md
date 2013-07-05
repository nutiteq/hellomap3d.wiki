Nutiteq SDK **does not do automatic reconfiguration** based on device screen size and display density, so with new "full HD" / XXHDPI screen you may see too small texts. 

### Map tile adjustment

Most tile sources is that their texts and other styles are designed based on web usage, and desktop DPI is much lower than mobile device. So if you show the tiles with 1:1 pixels (as Nutiteq SDK by default also does) then you may see get something like (click on image to see full screenshot):

<a href="https://dl.dropboxusercontent.com/u/3573333/public_web/noadjustmap.png">
![Default map with XXHDPI device](https://dl.dropboxusercontent.com/u/3573333/public_web/noadjustmap_small.png)
</a>

Nutiteq SDK has special method to enforce loading lower zoom (therefore lower resolution) tiles, but you need to turn it on with following code:
```java
    DisplayMetrics metrics = new DisplayMetrics();
    getWindowManager().getDefaultDisplay().getMetrics(metrics);
    float dpi = metrics.densityDpi;
    float adjustment = (1.0f - ((float)dpi / (float) DisplayMetrics.DENSITY_DEFAULT)) / 2.0f; 
    Log.debug("adjust DPI = "+dpi+" as zoom adjustment = "+adjustment);
    mapView.getOptions().setTileZoomLevelBias(adjustment);
```
Result:

<a href="https://dl.dropboxusercontent.com/u/3573333/public_web/dpiadjustmap.png">
![DPI adjusted map](https://dl.dropboxusercontent.com/u/3573333/public_web/dpiadjustmap%20copy.png)
</a>


### Label text size adjustment

### Text sizes

For vector texts on map there is simply texts size parameter in _TextStyle .setSize(),_ so you may want to adjust it based on DPI.