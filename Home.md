Welcome to the Oroboro wiki!

(!) = in work

# General Considerations

Oroboro is an open platform for collaborative design in SVG (scalable vector graphics).

## Unique Features

* live collaboration (any change made by a designer is instantly rendered to anyone who has editing or viewing permissions on the document)
* online database of reusable works (anyone can reuse works or parts from the public database)
* morphing feature for animations (in work)
* 2D animation (in work)
* SVG turtle graphics
* vectorial fractal rendering by mathematical rules
* boolean operations on polygons, with possibility to transform items with curves in multi-line polygons
* presentation mode for created works (can also be used as a Power Point application or as a portfolio gallery)
* protocols of attribution and rights management
* free

## Why SVG

* all issues with creating different types of resolutions (for designing mobile apps, game components etc.) are gone. You can scale infinitely. 
* no ugly pixels when zooming in
* [Semantic Web](http://www.w3.org/standards/semanticweb/) friendly
* unlimited possibilities of extension: animation, comic strips, atlases with svg components and layers of connectors and labels.

## Open Design & Open Source

This is an open source project, under GPLv3 license. Oroboro will remain free for anyone who contributes to the community by releasing their work under a comparable license. We may think about hosting a limited number of private works for free.

We are building a design community focused on empowering collaboration and reusability, much like the open source communities for programmers. Share to receive and to be noticed.

# Oroboro Editor

General Features:
* zoom in and out by mouse
* pan by clicking the white background and dragging it
* lock pan&zoom by clicking the lock icon - bottom right corner
* minimap of the document(file) and the canvas (white background) in the bottom right corner

## Items
### Item Types

* path -> simple path (only straight lines, for [boolean operations](http://en.wikipedia.org/wiki/Boolean_operations_on_polygons) ) and complex path (simplified to C)
* image
* text
* iFrame
* canvas
* parametrized path (simple, complex)
* formulae (with latex support)
* QRcode

### Editing Items
#### Item Appearance

* fill: color, opacity
* stroke: color, width, dasharray, linecap, linejoin, opacity
* general opacity

#### Item Position

* controls menu: exact control with pixel numeric values: x,y coordinates, center coordinates, width, height, rotation angle.
* by mouse: drag item, drag selector circles for changing dimensions, Shift + drag for maintaining ratio.
* 3D perspective: after selecting an element, click on the right bottom button or press Alt+3. Shift+drag for maintaining ratio.

#### Fine Tuning Paths

Point control by mouse (after selecting an element, click on the left bottom button or press Alt+P): 
* dragging
* deleting - double click on black point
* creating new simple point (straight line) - click on white midd point
* creating a new curve point (2 curves) - Shift + click on white midd point
* delete curve - double click on one of the orange attractors

Point control from controls menu (Points submenu) (!) - each point can be moved at the provided coordinates.

#### Item Operations

**in the controls menu, the operations are under the Actions submenu; some of them have keyboard shortcuts

* click item + press source: view and edit svg source
* click item + press clone / Alt+C: clone item inside the document
* click item + press delete / Alt+D: delete item from the document
* click item + press toFront / Alt+F: bring item to front, overlapping the other items (!)
* click item + press toBack / Alt+B: send item to back, being overlapped by all other items (!)
* click item + press toGroup / Alt+Up Arrow: select group containing the item if not a layer.
* click item + press group / Alt+G: create a group containing only the selected item

For any path:

* click item + press closeOpen: close / open paths
* click item + press mirrorH: flip item horizontally
* click item + press mirrorV: flip item vertically
* click item + press reverse: reverse order of path points
* click item + press splitPaths: separate subpaths to form separate items

For complex paths (with curves):

* click item + press simplify: transform curves into multiple straight lines - number of points shown in the upper left corner of the screen

### Item Iteractions (Actions submenu from controls menu)

2 or > different items: 
* click items + press group / Alt+G: create a group containing the selected items

2 simple paths (boolean operations):
* click items + press union: creates another item from the union of the paths
* click items + press difference: creates another item from the difference of the paths
* click items + press xor: creates another item from the xor of the paths
* click items + press intersection: creates another item from the intersection of the paths

#### Morphing 2 Paths

* morph frames: Shift+ click items + select morph type (morphopt) + mouse drag morph position (morphpos) -> first clicked item = source, second clicked item = destination; 

#### Animation

(!) Multiple types of animation between simple paths, based on the morph feature

## Groups
### Group Types

* layer
* simple group

### Editing Groups
#### Group Transform

Neutral matrix values: 1,0,0,1,0,0. Value meaning:
1. scale on x axis
2. skew on x axis
3. skew on y axis
4. scale on y axis
5. translate on x axis
6. translate on y axis

click group / click item from group + Alt+Up Arrow -> Transform submenu from controls menu:
* press reset: reset matrix to neutral values
* edit matrix string + press Enter
* edit / mouse click input box + drag up-down for changing individual matrix values

#### Group Operations

click group / click item from group + Alt+Up Arrow :
* press source: view and edit svg source for group and items/groups under it
* press clone / Alt+C: clones group and items/groups under it
* press delete / Alt+D: deletes group and items/groups under it
* press toFront/ Alt+F: brings group to overlap all other items and groups (!)
* press toBack / Alt+B: sends group to back, under all other items and groups (!)
* press toGroup / Alt+Up Arrow: select parent group, if not a layer
* press ungroup / Alt+U: deletes group and moves elements under the deleted group's parent
* press lockgroup / Alt+L: locks group for simultaneously moving the items under it 

#### Layer Operations

Layers are shown as pale colored rectangles, on the right of the screen

* click layer: show only items on that layer
* double click layer: hide layer from main view
* Shift+click layer: delete layer and all items/groups under it
* double click right upper layer (white): create new layer
* click right upper layer (white): shows all layers
* click item + click layer: move item on clicked layer

## Files
### File Types

* svg
* png
* jpeg
* javascript
* css
* text/plain

### Editing Files

#### File Info

Info submenu: creator, resolution, hierarchical path, file title, edit permissions, browse file in File Browser, reload file, reset view (reset zoom to neutral level).

### File Permissions

Info submenu. Add email addresses separated by a comma: ,
The email addresses must have an oroboro account.

### File Operations

Actions submenu
* press source: view and edit svg source
* saveNew: makes a copy of the entire file and opens the new file in another tab
* addElement: adds a public database element to the file

## In Plan

* release version 0.0.5 with faster loading and interaction time
* export file / item / group as png
* 2D animation
* mobile app (tablets, phones)
* download all personal works in all formats
* integration with the vectorial fractals creator