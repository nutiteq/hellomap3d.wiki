Nutiteq SDK supports also 3D models on map. 

It is important to know that the **model must be quite simple** to fit to device memory. Best if they are 5 walls with textures, especially if you want to have bigger regions like whole city. Most models you can find from http://sketchup.google.com/3dwarehouse/ are way too nice and complicated, have hundreds of thousands or millions vertexes and you will see OutOfMemory exceptions.

Nutiteq SDK uses own internal format (NML) to keep 3D models, the data is highly pre-processed to optimise mobile rendering speed and reduce memory usage in general zoom levels. Nutiteq provides command-line converter tool for KMZ/Collada models which can be exported from Trimple Sketchup or downloaded from the 3D Warehouse. If you are interested, **please contact nutiteq@nutiteq.com**. We can do free test/sample conversions for you. In principle you can also build 3D models with code, using com.nutiteq.nmlpackage classes, but usually converter approach is more practical.

So the steps are:
 1. Make sure that you have SDK nutiteq-3dsdk-1.0.38pre.jar and protobuf-java-2.4.1-lite.jar in your project libs folder
 2. Download [Transamerica 3D Model](https://dl.dropbox.com/u/3573333/public_web/transamerica2.nml) and copy to your device /sdcard folder. [source](http://sketchup.google.com/3dwarehouse/details?mid=e9f105619b1989fb7c1c5059db53898f&prevstart=0)
 3. Add following after setBaseLayer() in HelloMap3DActivity.java:
```java
        // define style for 3D to define minimum zoom = 0 
        ModelStyle modelStyle = ModelStyle.builder().build();
        StyleSet<ModelStyle> modelStyleSet = new StyleSet<ModelStyle>(null);
        modelStyleSet.setZoomStyle(0, modelStyle);
        
        // add real layer
        NMLModelDbLayer modelLayer = new NMLModelDbLayer(new EPSG3857(),
                "/sdcard/transamerica2.nml", modelStyleSet);
        
        mapView.getLayers().addLayer(modelLayer);
```
 4. Run the app, zoom in enough and you should see:
![Transamerica in 3D on Android](https://dl.dropbox.com/u/3573333/public_web/transamerica3d_screen.png)
 
ps. The internal NML 3D model format is not fixed yet, given sample is tested with SDK 1.0.38 and it may be incompatible with older or newer versions.