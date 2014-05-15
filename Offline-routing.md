[graphhopper](http://www.graphhopper.com) is creating open source Java routing library which can run also on Android device. It uses Mapsforge .map files, and creates own graphs on top of it.

AdvancedMap sample has **GraphhopperRouteActivity.java** which enables to open a graphhopper graph file package and calculates route between two clicks on map. It shows route as _Line_, and puts _Markers_ to start, end and turn points. To detect clicks there is special _MapListener_  _RouteMapEventListener.java_.

Sample data for Ontario, Canada: [canada-ontario-gh3.zip (207 MB)](https://dl.dropboxusercontent.com/u/3573333/mapdata/graphhopper-0.3/canada-ontario-gh3.zip). AdvancedMap3D sample app requires data files to be uncompressed, so you would need two extra steps after downloading a ghz or zip file:

 1. rename ghz to zip (if it was not zip alread), and unzip it
 2. put all unzipped files (.map, edges, nodes etc) to a folder called &lt;filename&gt;-gh. For example europe_great-britain-gh must have europe_great-britain.map and all the other files

Please contact sales@nutiteq.com about availability of routable map data packages with OpenStreetMap or commercial map data.

![graphhopper route with Nutiteq SDK](https://dl.dropboxusercontent.com/u/3573333/public_web/graphhopper.png)