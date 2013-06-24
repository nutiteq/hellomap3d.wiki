Following are some typical code samples compared in old SDK and new.

## Init of map

**a) Old SDK:**
```java
// 1. define object
        this.theMap = new BasicMapComponent(this.mgmapsLicenseKey, 
                                            new AppContext(this), 
                                            1, 
                                            1, 
                                            new WgsPoint(0, 0), 
                                            12);  
// 2. set base map
        this.theMap.setMap(new CloudMade(this.cloudMadeApiKey, "", 256, 1)); 

// 3. some options
        this.theMap.setPanningStrategy(new ThreadDrivenPanning()); 
        this.theMap.setControlKeysHandler(new AndroidKeysHandler());
        this.theMap.setTouchClickTolerance(200);
// 4. caching
        this.theMap.setNetworkCache(this.getCachingChain());
// 5. start map
        this.theMap.startMapping();
```
**b) new SDK**

Note that it has some new features, so there is more code

```java
// enable SDK logging (to logcat with given tag) for easier troubleshooting
        Log.enableAll();
        Log.setTag("upgraded");

// 1. Map object is created from Layout XML
        this.theMap = (MapView) findViewById(R.id.map);

// 2. set base map
        this.proj = new EPSG3857();
        this.theMap.getLayers().setBaseLayer(new TMSMapLayer(this.proj, 0, 20, 11,
                "http://b.tile.cloudmade.com/8ee2a50541944fb9bcedded5165f09d9/1/256/", "/", ".png"));

// 3. set some needed options
 // define new configuration holder object
        this.theMap.setComponents(new Components());
        
        // set sky bitmap
        this.theMap.getOptions().setSkyDrawMode(Options.DRAW_BITMAP);
        this.theMap.getOptions().setSkyOffset(4.86f);
        this.theMap.getOptions().setSkyBitmap(
                UnscaledBitmapLoader.decodeResource(getResources(),
                        R.drawable.sky_small));

        // Map background, visible if no map tiles loaded
        this.theMap.getOptions().setBackgroundPlaneDrawMode(Options.DRAW_BITMAP);
        this.theMap.getOptions().setBackgroundPlaneBitmap(
                UnscaledBitmapLoader.decodeResource(getResources(),
                        R.drawable.background_plane));
          
        this.theMap.getOptions().setClearColor(Color.WHITE);

        // Modify mapview options to make it smoother 
        this.theMap.getOptions().setPreloading(true);
        this.theMap.getOptions().setSeamlessHorizontalPan(false);
        this.theMap.getOptions().setTileFading(true);
        this.theMap.getOptions().setKineticPanning(true);
        this.theMap.getOptions().setDoubleClickZoomIn(true);
        this.theMap.getOptions().setDualClickZoomOut(true);

        // set memory usage limits
        this.theMap.getOptions().setTextureMemoryCacheSize(40 * 1024 * 1024);
        this.theMap.getOptions().setCompressedMemoryCacheSize(8 * 1024 * 1024);

// 4. caching - we allocate 1GB, but not more than 50% of free SDCARD memory for persistent cache
        File cacheDir = this.getDatabasePath("mapcache");
        StatFs statFs = new StatFs("/sdcard");
        long freespace = (long)statFs.getAvailableBlocks() *  (long)statFs.getBlockSize();
        Log.debug("Free space of " + cacheDir.getAbsolutePath() + " is " + freespace);
        int cacheSizeWish = 1000 * 1024 * 1024; // 1 GB

        // do not take more than 50% of free space for caches
        long cacheSize = (cacheSizeWish * 2) >= freespace ? freespace / 2  : cacheSizeWish;
        Log.debug("File cache set to  " + cacheSize);
        this.theMap.getOptions().setPersistentCachePath(cacheDir.getPath());
        this.theMap.getOptions().setPersistentCacheSize((int) cacheSize);

// 5. start map - same as old SDK
        this.theMap.startMapping();
```

