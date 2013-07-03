## Introduction
AdvancedMap project has **com.nutiteq.editable.EditableMapView** class, which is extension of MapView for interactivity on map. Specifically it has logics of editing of vector elements: points, markers, lines, polygons. It is done in top of core SDK with no special functions or changes in the core or MapView itself.

There are several sample app Activities for data editing:

* [EditableCartoDbMapActivity.java](https://github.com/nutiteq/hellomap3d/blob/master/AdvancedMap3D/src/main/java/com/nutiteq/advancedmap/EditableCartoDbMapActivity.java) - edit data in CartoDB table, using their online API. Sample is with some Nutiteq test tables.
* [EditableSpatialiteMapActivity.java](https://github.com/nutiteq/hellomap3d/blob/master/AdvancedMap3D/src/main/java/com/nutiteq/advancedmap/EditableSpatialiteMapActivity.java) - select Spatialite file, one table from it, and edit the data. This is sample for offline editing.

## Basic usage

1. Instead of MapView use EditableMapView
1. Configure map settings and base layer (usually a raster layer), as in usual app.
1. Add editable layer. AdvancedMap has two implementations: _EditableCartoDbVectorLayer_ and _EditableSpatialiteLayer_, more details what is special about editable vector layer see the next chapter.

**EditableCartoDbVectorLayer** takes several special arguments: 

* your CartoDB account data (account name and key)
* SQL templates for select, insert, update and delete. Most probably you need to care about table name there only, otherwise it is same as in sample code. But you can add here extra logic, like updating several tables with one update, add PostGIS functions etc.
* Styles for all used geometry types
* Multigeometry - saves data as MULTI* elements. Note that Nutiteq SDK does not keep multipolygon/line elements, during data reading it decomposes them to simple elements. Therefore EditableCartoDbVectorLayer **does not show MULTI* elements** (e.g. MultiPolygons) which have more than 1 component.

**EditableSpatialiteLayer** arguments:

* Spatialite connection: file path, table name, column
* Additional table columns to be added to userData
* Maximum number of loaded objects
* Styles for all used geometry types

A difference from CartoDB is that Spatialite implementation creates SQL commands itself, based on metadata in the file itself, and given parameters. 

1. Define editor listener _EditableMapView.EditEventListener_. This is specific listener for number of editing events. You may want to implement there:

* snapElementVertex - snap to another element vertex
* onElementChanged - save element change to the layer storage
* onElementDeleted - save deletion to the storage
* onElementSelected/onElementDeselected - update UI for specific element types
* onDragStart/onDrag/onDragEnd - actions, perhaps also UI updates during dragging. No need to save here, onElementChanged will called also after drag

1. Add editing controls (optional, but suggested). You probably want UI controls (on-screen buttons) to have some editing functions: add new object, delete, save, undo/redo, save changes. The visibility and state of the objects could change based on current editing and object selection state, what you get from EditEventListener events.

## Editable Vector Layer

