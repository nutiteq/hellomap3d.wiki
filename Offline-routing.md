[graphhopper](http://www.graphhopper.com) is creating open source Java routing library which can run also on Android device. It uses Mapsforge .map files, and creates own graphs on top of it.

AdvancedMap sample has **GraphhopperRouteActivity.java** which enables to open a graphhopper graph file package and calculates route between two clicks on map. It shows route as _Line_, and puts _Markers_ to start and end. To detect clicks there is special _MapListener_  _RouteMapEventListener.java_.

Number of Graphhopper datasets can be downloaded from: http://kaart.nutiteq.ee/graphhopper/maps - there are different directories based on graphhopper.jar library versions. AdvancedMap3D sample app requires data files to be uncompressed, so you would need two extra steps after downloading a ghz file:

 1. rename ghz to zip, and unzip it
 2. put all unzipped files (.map, edges, nodes etc) to a folder called &lt;filename&gt;-gh. For example europe_great-britain-gh must have europe_great-britain.map and all the other files

![graphhopper route with Nutiteq SDK](https://dl.dropbox.com/u/3573333/public_web/route-germany.png)