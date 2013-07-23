## Introduction
AdvancedMap project has **com.nutiteq.editable.EditableMapView** class, which is extension of MapView for interactivity on map. Specifically it has logics of editing of vector elements: points, markers, lines, polygons. It is done in top of core SDK with no special functions or changes in the core or MapView itself.

There are several sample app Activities for data editing:

* **Editable CartoDB** - edit data in CartoDB table, using their online API. Sample is with some Nutiteq test tables.
* **Editable Spatialite**-  select Spatialite file, one table from it, and edit the data. This is sample for offline editing.

Basic editing logics for polygons, lines and points is same for both, see following video:

<a href="http://vimeo.com/69880880">![Editing video sample](https://dl.dropboxusercontent.com/u/3573333/public_web/vimeo_editview.png)</a>

## General editable Layer usage steps

### 1. Create view 
Instead of MapView use EditableMapView

### 2. Configure view 
Configure map settings and base layer (usually a raster layer), as in usual app.

### 3. Add editable layer

AdvancedMap has two ready-made sample implementations: [[Editable CartoDB Layer]] and [[Editable Spatialite Layer]]. You can create own layer implementations, see next chapter about this.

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