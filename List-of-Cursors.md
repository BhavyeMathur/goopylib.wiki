The Goopy library currently supports all the cursors supported by Tkinter and does not support custom cursors. 

To use these cursors on a graphics object, simply type the name (string given next to the thumbnails) of the cursor into the cursor parameter of the graphic object (detailed more in the GraphicsObject Wiki):

```python
from goopy.objects.Rectangle import Rectangle
from goopy.GraphWin import GraphWin
from goopy.Point import Point

window = GraphWin(title="Cursor Example", width=600, height=600, autoflush=False)

rect = Rectangle(Point(100, 100), Point(500, 500), cursor="select").draw(window)

while True:
    window.update_win()

```

This code makes the cursor change to the select hand whenever you hover over the rectangle and back to an arrow when you don't. The arrow is the default cursors. 

![Code Output](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/CursorExample.png)

Goopy also has some cursors that change automatically, take this for example: 

```python
from goopy.objects.Rectangle import Rectangle
from goopy.GraphWin import GraphWin
from goopy.Point import Point

window = GraphWin(title="Cursor Example", width=600, height=600, autoflush=False)

rect = Rectangle(Point(100, 100), Point(500, 500), cursor="select").draw(window)
rect.set_resizable(top=True, bottom=True, left=True, right=True)

while True:
    window.update_win()
```

This code is exactly the same as the previous, except we tell Goopy that we want to be able to resize the rectangle in all 4 directions. Thus, when you hover over an edge of the rectangle, the cursor changes:

![Code Output](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/CursorExample2.png)

Here is a list of Cursors with their thumbnails:

<br>

## Arrows

1. ![arrow thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/arrow.png) arrow (default)
2. ![small-arrow thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/small-arrow.png) small-arrow 
3. ![question-arrow thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/question-arrow.png) 
question-arrow 
4. ![flipped-pointer thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/flipped-pointer.png) flipped-pointer 
5. ![flipped-arrow thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/flipped-arrow.png) 
flipped-arrow 
6. ![thin-flipped-arrow thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/flipped-arrow.png) 
thin-flipped-arrow 
7. ![pointer-arrow thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/pointer-arrow.png) 
pointer-arrow 
8. ![rotating-arrow thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/rotating-arrow.png) 
rotating-arrow


<br>

## Select & Common

1. ![select thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/select.png) select
2. ![x thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/x.png) x
3. ![move thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/move.png) move
4. ![crosshair thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/crosshair.png) crosshair
5. ![text-cursor thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/text-cursor.png) text-cursor
6. ![loading thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/loading.png) loading

<br>

## Based Arrows

![based-down-arrow thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/based-down-arrow.png) based-down-arrow
![based-up-arrow thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/based-up-arrow.png) based-up-arrow

<br>

## Corner Cursors

1. ![bottom-left-corner thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/bottom-left-corner.png) bottom-left-corner
![bottom-left-corner-arrow thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/bottom-left-corner-arrow.png) bottom-left-corner-arrow

2. ![bottom-right-corner thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/bottom-right-corner.png) bottom-right-corner
![bottom-right-corner-arrow thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/bottom-right-corner-arrow.png) bottom-right-corner-arrow

3. ![top-left-corner thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/top-left-corner.png) top-left-corner
![top-left-corner-arrow thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/top-left-corner-arrow.png) top-left-corner-arrow

4. ![top-right-corner thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/top-right-corner.png) top-right-corner
![top-right-corner-arrow thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/top-right-corner-arrow.png) top-right-corner-arrow


<br>

## T-Cursors

![top-t thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/top-t.png) top-t
![bottom-t thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/bottom-t.png) bottom-t
![left-t thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/left-t.png) left-t
![right-t thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/right-t.png) right-t


<br>

## Directional Arrows

![up-arrow thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/up-arrow.png) up-arrow
![up-arrow-thin thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/up-arrow-thin.png) up-arrow-thin
![down-arrow thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/down-arrow.png) down-arrow
![left-arrow thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/left-arrow.png) left-arrow
![right-arrow thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/right-arrow.png) right-arrow


<br>

## Resizing Arrows

![double-arrow thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/double-arrow.png) double-arrow
![horizontal-resizing-arrow thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/horizontal-resizing-arrow.png) horizontal-resizing-arrow
![vertical-resizing-arrow thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/vertical-resizing-arrow.png) vertical-resizing-arrow
![sizing thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/sizing.png) sizing


<br>

## Downloading Cursors

![top-download thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/top-download.png) top-download
![download thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/download.png) download
![left-download thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/left-download.png) left-download
![right-download thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/right-download.png) right-download


<br>

## Less-Common

![plus thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/plus.png) plus
![diamond-plus thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/diamond-plus.png) diamond-plus
![inverted-plus thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/inverted-plus.png) inverted-plus
![t-cross thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/t-cross.png) t-cross


<br>

## Shapes

![circle thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/circle.png) circle
![donut thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/donut.png) donut
![heart thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/heart.png) heart
![box thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/box.png) box
![target thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/target.png) target
![spiral thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/spiral.png) spiral
![diamond-box thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/diamond-box.png) diamond-box
![blackbox thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/blackbox.png) blackbox
![iron-cross thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/iron-cross.png) iron-cross


<br>

## Buttons

![left-button thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/left-button.png) left-button
![right-button thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/right-button.png) right-button
![middle-button thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/middle-button.png) middle-button
![mouse thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/mouse.png) mouse


<br>

## Misc & Objects

![bird thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/bird.png) bird
![boat thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/boat.png) boat
![sailboat thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/sailboat.png) sailboat
![clock thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/clock.png) clock
![maze thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/maze.png) maze
![maze-symbol thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/maze-symbol.png) maze-symbol
![mug thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/mug.png) mug
![shuttle thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/shuttle.png) shuttle
![pencil thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/pencil.png) pencil
![pirate thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/pirate.png) pirate
![diamond-plus thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/diamond-plus.png) diamond-plus
![spider thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/spider.png) spider
![star thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/star.png) star
![stickman thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/stickman.png) stickman
![spraycan thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/spraycan.png) spraycan
![umbrella thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/umbrella.png) umbrella
![virus thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/virus.png) virus
![volcano thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/volcano.png) volcano
![pointer thumbnail](https://github.com/BhavyeMathur/goopy/blob/master/Documentation/CursorThumbnails/pointer.png) pointer