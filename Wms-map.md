Here is a RasterLayer implementation which calculates WMS request parameters for each tile, and initiates tile download task. Most tricky ones are bounding box parameters, especially if the WMS does not talk same projection as your base layer is. 

Using this as sample you can also create your own other raster tile implementations.

To add the layer to the app:
```
  WmsLayer wmsLayer = new WmsLayer(this.proj, 0, 19, 1003, "http://MYSERVER/geoserver/MYSERVICE/wms?transparent=true&", "", "MYLAYER1,MYLAYER2", "image/png", this.proj);
  mapView.getLayers().addLayer(wmsLayer);

```

And here is the **WmsLayer.java**:
```
package com.nutiteq.app.layers;

import com.nutiteq.components.MapPos;
import com.nutiteq.components.TileQuadTreeNode;
import com.nutiteq.log.Log;
import com.nutiteq.projections.EPSG3857;
import com.nutiteq.projections.Projection;
import com.nutiteq.rasterlayers.RasterLayer;
import com.nutiteq.tasks.NetFetchTileTask;
import com.nutiteq.utils.Utils;
import com.vividsolutions.jts.geom.Envelope;

public class WmsLayer extends RasterLayer {

    private String layer;
    private String format;
    private String style;
    private Projection dataProjection;

    /**
     * WMS Map Server API to requests data based on tiles
     * 
     * @param projection
     *            Projection for your map
     * @param minZoom
     * @param maxZoom
     * @param id
     *            unique ID used in caching
     * @param baseUrl
     *            For geoserver example:
     *            http://MYSERVER/geoserver/SERVICE/wms?transparent=true&
     * @param style
     *            for Style parameter in WMS request
     * @param layer
     *            for Layers parameter
     * @param format
     *            for Format parameter
     * @param dataProjection
     *            Used to give SRS and recalculate BBOX parameters where needed.
     *            Normally use the same as for projection parameter.
     *            Warning: it may be OK to use different projections in some
     *            special cases (e.g. EPSG:3857 for map and EPSG:4236 for WMS),
     *            but on most other cases you should have same projection as for
     *            layer, otherwise you will have inaccurate map!
     */
    public WmsLayer(Projection projection, int minZoom, int maxZoom, int id,
            String baseUrl, String style, String layer, String format,
            Projection dataProjection) {
        super(projection, minZoom, maxZoom, id, baseUrl);
        this.style = style;
        this.layer = layer;
        this.format = format;
        this.dataProjection = dataProjection;

    }

    @Override
    public void fetchTile(TileQuadTreeNode tile) {

        Log.debug("WmsMap for tile " + tile);

        if (tile.zoom < minZoom || tile.zoom > maxZoom) {
            return;
        }

        // TileUtils gives always EPSG:3857 envelope. For other projections
        // better approach would be nice, like calculation from tiles using
        // dataProjection directly.
        Envelope envelope = TileUtils.TileBounds(tile.x, tile.y, tile.zoom);

        EPSG3857 epsg3857 = new EPSG3857();
        String bbox = "" + envelope.getMinX() + "," + envelope.getMinY() + ","
                + envelope.getMaxX() + "," + envelope.getMaxY();
        Log.debug("wmsmap original envelope bbox " + bbox);
        if (!dataProjection.name().equals(epsg3857.name())) {
            // recalculate to WMS dataProjection via WGS84
            MapPos bottomLeft = epsg3857.toWgs84((float) envelope.getMinX(),
                    (float) envelope.getMinY());
            MapPos topRight = epsg3857.toWgs84((float) envelope.getMaxX(),
                    (float) envelope.getMaxY());
            Log.debug("WmsMap bottomLeft " + bottomLeft + " topRight "
                    + topRight);
            bbox = "" + dataProjection.fromWgs84(bottomLeft.x, bottomLeft.y).x
                    + ","
                    + dataProjection.fromWgs84(bottomLeft.x, bottomLeft.y).y
                    + "," + dataProjection.fromWgs84(topRight.x, topRight.y).x
                    + "," + dataProjection.fromWgs84(topRight.x, topRight.y).y;
            Log.debug("wmsmap recalculated bbox " + bbox);
        } else {
            Log.debug("wmsmap keeps original bbox " + bbox);
        }

        StringBuffer url = new StringBuffer(
                Utils.prepareForParameters(location));
        url.append("LAYERS=").append(Utils.urlEncode(layer));
        url.append("&FORMAT=").append(Utils.urlEncode(format));
        url.append("&SERVICE=WMS&VERSION=1.1.0");
        url.append("&REQUEST=GetMap");
        url.append("&STYLES=").append(Utils.urlEncode(style));
        url.append("&EXCEPTIONS=").append(
                Utils.urlEncode("application/vnd.ogc.se_inimage"));
        url.append("&SRS=").append(Utils.urlEncode(dataProjection.name()));
        url.append("&WIDTH=256&HEIGHT=256");
        url.append("&BBOX=").append(Utils.urlEncode(bbox));
        String urlString = url.toString();
        Log.info("WmsLayer: Start loading " + urlString);
        
        // finally you need to add a task with download URL to the raster tile download pool
        components.rasterTaskPool.execute(new NetFetchTileTask(tile,
                components, tileIdOffset, urlString));
    }

    @Override
    public void flush() {
    }
}

```