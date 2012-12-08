There are several ways how to indicate user location. Normal Markers and Points are immutable, so they need to be deleted and added again if location changes. Better way is to use DynamicMarker, which is mutable and can change it's coordinates. But this cannot indicate location accuracy. Below we demonstrate advanced drawing using SDK OpenGL handler API, for the case of GPS location animation. With OpenGL skills you can even add complex 3D models with same API.

1. **Create new Class MyLocationCircle**, which is the visible element on map. It is different from Markers and other geographical objects, as it not meant to be added to a layer, only used in OpenGL context for drawing.

This Class has two API methods: setLocation to change GPS coordinates, and draw() which has OpenGL commands to draw circle for particular frame.

```java

package com.nutiteq.hellomap;

import java.nio.ByteBuffer;
import java.nio.ByteOrder;
import java.nio.FloatBuffer;

import javax.microedition.khronos.opengles.GL10;

import android.location.Location;

import com.nutiteq.components.ImmutableMapPos;
import com.nutiteq.projections.Projection;
import com.nutiteq.utils.Const;

public class MyLocationCircle {
    private static final int NR_OF_CIRCLE_VERTS = 24;
    private FloatBuffer circleVertBuf;
    private float circleX;
    private float circleY;
    private float circleRadius;
    private float circleScale;
    private float circleAlpha = 1.0f;
    private boolean visible = false;
    
    MyLocationCircle() {
        // Create circle vertex array for later use in drawing
        ByteBuffer byteBuffer = ByteBuffer
                .allocateDirect((NR_OF_CIRCLE_VERTS + 2) * 3 * Float.SIZE / 8);
        byteBuffer.order(ByteOrder.nativeOrder());
        circleVertBuf = byteBuffer.asFloatBuffer();
        float degreesPerVert = 360.0f / NR_OF_CIRCLE_VERTS;
        circleVertBuf.put(0);
        circleVertBuf.put(0);
        circleVertBuf.put(0);
        for (float tsj = 0; tsj < 360; tsj += degreesPerVert) {
            circleVertBuf.put(android.util.FloatMath.cos(tsj * Const.DEG_TO_RAD));
            circleVertBuf.put(android.util.FloatMath.sin(tsj * Const.DEG_TO_RAD));
            circleVertBuf.put(0);
        }
        circleVertBuf.put(1);
        circleVertBuf.put(0);
        circleVertBuf.put(0);
        circleVertBuf.position(0);
    }
    
    /**
     * Draw circle, called for each frame
     * @param gl OpenGL context
     * @param zoomPow2 Zoom level in power of 2, to calculate easily fixed size on map
     */
    public void draw(GL10 gl, float zoomPow2){
        if(!visible){
            return;
        }

        // calculate circle max radius in OpenGL units
        // make sure that it is at least minimum radius, otherwise is too small in general zoom
        float circleScaleMax = Math.max(
                Const.UNIT_SIZE * circleRadius / 7500000f, // based on GPS accuracy. This constant depends on latitude
                Const.UNIT_SIZE / zoomPow2 * 0.2f); // minimum, fixed value
        float circleScaleStep = circleScaleMax / 100.0f;
        float circleAlphaStep = -circleScaleStep
                / (circleScaleMax - circleScaleStep);
        
        gl.glBindTexture(GL10.GL_TEXTURE_2D, 0);

        // Colour is yellow (R=1,G=1,B=0)
        gl.glColor4f(1, 1, 0, circleAlpha);

        gl.glVertexPointer(3, GL10.GL_FLOAT, 0, circleVertBuf);

        gl.glPushMatrix();
        gl.glTranslatef(circleX, circleY, 0);
        
        gl.glScalef(circleScale , circleScale , 1);
        gl.glDrawArrays(GL10.GL_TRIANGLE_FAN, 0, NR_OF_CIRCLE_VERTS + 2);
        gl.glPopMatrix();

        // circleScale is size of circle for current frame,
        // in range of 1...circleScaleMax, step circleScaleStep
        // also drawing transparency (alpha channel) is reduced for larger circles
        circleScale += circleScaleStep;
        circleAlpha += circleAlphaStep;
        if (circleScale > circleScaleMax) {
            circleScale = 0.0f;
            circleAlpha = 1.0f;
        }       
    }

    public void setVisible(boolean visible) {
        this.visible = visible;
    }

    public void setLocation(Projection proj, Location location) {
        ImmutableMapPos mapPos = proj.fromWgs84((float) location.getLongitude(),
                (float) location.getLatitude());
        this.circleX = proj.toInternal(mapPos.x, mapPos.y).x;
        this.circleY = proj.toInternal(mapPos.x, mapPos.y).y;
        this.circleRadius = location.getAccuracy();
        
    }
}
```

2. **Extend Map Listener** to handle MyLocationCircle. We add MyLocationCircle there as a class member, add a setter for it, and call it's draw() method in onDrawFrameBefore3D() method.

```java

    private MyLocationCircle locationCircle;
    public void setLocationCircle(MyLocationCircle locationCircle) {
        this.locationCircle = locationCircle;
    }
    @Override
    public void onDrawFrameBefore3D(GL10 gl, float zoomPow2) {
        if(this.locationCircle != null){
            this.locationCircle.draw(gl, zoomPow2);
        }
    }

```

3. Now we **add LocationListener to our map Activity**, and pass locations when we have one from GPS or Network-based sensor. Let's create GPS initialiser as separate method:

```java

    protected void initGps(final MyLocationCircle locationCircle) {
        final Projection proj = mapView.getLayers().getBaseLayer().getProjection();
        
        LocationListener locationListener = new LocationListener() 
        {
            public void onLocationChanged(Location location) {
                 if (locationCircle != null) {
                     locationCircle.setLocation(proj, location);
                     locationCircle.setVisible(true);
                 }
            }

            public void onStatusChanged(String provider, int status, Bundle extras) {}

            public void onProviderEnabled(String provider) {}

            public void onProviderDisabled(String provider) {}
        };
        
        LocationManager locationManager = (LocationManager) this.getSystemService(Context.LOCATION_SERVICE);
        
        locationManager.requestLocationUpdates(LocationManager.NETWORK_PROVIDER, 10000, 100, locationListener);
        locationManager.requestLocationUpdates(LocationManager.GPS_PROVIDER, 1000, 0, locationListener);

    }
```

4. And finally we define and initialise MyLocationCircle in map Activity:

```java

    public void onCreate(Bundle savedInstanceState) {
     ...

        // Set rendering to continous mode, so MyLocation.draw will be called regularly
        mapView.setRenderMode(GLSurfaceView.RENDERMODE_CONTINUOUSLY);

     ...

        mapView.startMapping();

     ...

        // add GPS My Location functionality 
        MyLocationCircle locationCircle = new MyLocationCircle();
        mapListener.setLocationCircle(locationCircle);
        initGps(locationCircle);
    }
```