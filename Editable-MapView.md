## Introduction
AdvancedMap project has **com.nutiteq.editable.EditableMapView** class, which is extension of MapView for interactivity on map. Specifically it has logics of editing of vector elements: points, markers, lines, polygons. It is done in top of core SDK with no special functions or changes in the core or MapView itself.

There are several sample app Activities for data editing:

* [EditableCartoDbMapActivity.java](https://github.com/nutiteq/hellomap3d/blob/master/AdvancedMap3D/src/main/java/com/nutiteq/advancedmap/EditableCartoDbMapActivity.java) - edit data in CartoDB table, using their online API. Sample is with some Nutiteq test tables.
* [EditableSpatialiteMapActivity.java](https://github.com/nutiteq/hellomap3d/blob/master/AdvancedMap3D/src/main/java/com/nutiteq/advancedmap/EditableSpatialiteMapActivity.java) - select Spatialite file, one table from it, and edit the data. This is sample for offline editing.

<a href="http://vimeo.com/69880880">![Editing video sample](https://dl.dropboxusercontent.com/u/3573333/public_web/vimeo_editview.png)</a>


## Basic usage

### 1. Create view 
Instead of MapView use EditableMapView

### 2. Configure view 
Configure map settings and base layer (usually a raster layer), as in usual app.

### 3. Add editable layer

AdvancedMap has two ready-made sample implementations: _EditableCartoDbVectorLayer_ and _EditableSpatialiteLayer_. You can create own layer implementations, see next chapter about this.

**EditableCartoDbVectorLayer** takes several special arguments: 

* Your CartoDB account data (account name and key)
* SQL templates for select, insert, update and delete. Most probably you need to care about table name there only, otherwise it is same as in sample code. But you can add here extra logic, like updating several tables with one update, add PostGIS functions etc.
* Styles for all used geometry types
* Multigeometry - saves data as MULTI* elements. Note that Nutiteq SDK does not keep multipolygon/line elements, during data reading it decomposes them to simple elements. Therefore EditableCartoDbVectorLayer **does not show MULTI* elements** (e.g. MultiPolygons) which have more than 1 component.

**EditableSpatialiteLayer** arguments:

* Spatialite connection: file path, table name, column
* Additional table columns to be added to userData
* Maximum number of loaded objects
* Styles for all used geometry types

A difference from CartoDB is that Spatialite implementation creates SQL commands itself, based on metadata in the file itself, and given parameters. 

### 4. Define EditableMapView.EditEventListener

This is specific listener for number of editing events. Add it to EditableMapView. You may want to implement there:

* snapElementVertex - snap to another element vertex
* onElementChanged - mark element as changed (or save to data source)
* onElementDeleted - remove element from the layer
* onElementSelected/onElementDeselected - update UI for specific element types
* onDragStart/onDrag/onDragEnd - actions, perhaps also UI updates during dragging. No need to save here, onElementChanged will called also after drag

### 5. Add editing controls (optional)

Unless your editor is just for single object, then you probably want UI controls (on-screen buttons) to have some editing functions: to add new object, delete, save, undo/redo, save changes. The visibility and state of the objects could change based on current editing and object selection state, what you get from EditEventListener events. See the editable map activity samples how to use controls.

The samples include also undo/redo functions, and a stack to keep object state stack for this. There is also object property editor, which enables to change object name.

### 6. Customize editor overlay layer (optional)

Editable view uses special overlay layer for displaying control points that can be dragged around. It is possible to customize the styles of the control points. OverlayLayerStyle provides 3 styles for control points in different states: normal control points, virtual control points and active (dragged) control points. By default, small half-transparent circles are used, but any other bitmap can be used also.

Overlay layer is created/removed dynamically by EditableMapView object. It is important to always call EditableMapView.stopMapping when Activity receives onStop event - otherwise the duplicate overlay layers can be created after device orientation changes.

## Create editable Vector Layer

Minimum requirements editable vector layer implementation:

1. extend EditableGeometryDbLayer
1. Implement data read methods: queryElements to get data, and getDataExtent to get extent
1. Implement data write methods: insertElement, updateElement, deleteElement for to your storage
1. Implement some additional methods: cloneUserData, createLabel