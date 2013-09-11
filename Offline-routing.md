[graphhopper](http://www.graphhopper.com) is creating open source Java routing library which can run also on Android device. It uses Mapsforge .map files, and creates own graphs on top of it.

AdvancedMap sample has **GraphhopperRouteActivity.java** which enables to open a graphhopper graph file package and calculates route between two clicks on map. It shows route as _Line_, and puts _Markers_ to start and end. To detect clicks there is special _MapListener_  _RouteMapEventListener.java_.

This is how own graph can be created for any region, with a sample of Cuba. You must have [osmosis](http://wiki.openstreetmap.org/wiki/Osmosis) with mapsforge plugin installed.

1. get cuba.poly file from http://downloads.cloudmade.com/ . They have also .osm files, but these are quite old, so better create newest one from OSM data
2. download central-america-latest.osm.bz2 file from http://download.geofabrik.de . These are up-to-date
3. create .osm file for Cuba: 
`
bin/osmosis --read-xml file="central-america-latest.osm.bz2" --bounding-polygon file="cuba.poly" --write-xml file="cuba.osm"
`
4. create cuba.map file for mapsforge: 
`
osmosis --read-xml file="cuba.osm" --mapfile-writer file="cuba.map" bbox=19.27,-85.34,23.73,-73.67 map-start-zoom=7 map-start-position=21.05,-78.76
`
5. created graphhopper file. Get a clone of graphhoper repo from [graphhopper github](https://github.com/graphhopper/graphhopper), edit _config.properties_ to set _osmreader.levelgraph=true_ and 
`
./run.sh cuba.osm
`
6. copy cuba.map to cuba-gh folder, and whole cuba-gh folder to your device sdcard. I suggest /sdcard/graphhopper/maps folder, then it will be usable with graphhopper own demo app also. 

Graphhopper has no feature to get detailed route instructions yet, just route line and lenght calculations. So no real turn-by-turn navigation, but it is quite fast (route of 500+ km takes less than a second) and promising. 

Graphhopper 0.1 version datasets can be found from: http://graphhopper.com/public/maps/0.1/ . AdvancedMap3D sample requires data files to be uncompressed, so you would need two extra steps after downloading a ghz file:
1. rename ghz to zip, and unzip it
2. put all unzipped files (.map, edges, nodes etc) to a folder called <filename>_gh. For example europe_great-britain-gh would have europe_great-britain.map and all the other files

![graphhopper route with Nutiteq SDK](https://dl.dropbox.com/u/3573333/public_web/route-germany.png)