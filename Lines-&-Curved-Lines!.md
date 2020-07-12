# The Line Class

The line class helps you draw straight line segments very simply just like this:

```python
from goopylib.objects.Line import Line  # To only import the Line object
from goopylib.objects.imports import *  # Import all the basic objects & classes required to make an application/game

window = GraphWin("Creating a line!", width=800, height=800, autoflush=False)

line_example = Line(Point(200, 200), Point(500, 300)).draw(window)  # This should create a simple straight line between the 2 coordinates

while True:
    window.update_win()
```
![Example Screenshot](https://github.com/BhavyeMathur/goopylib/blob/master/Documentation/Objects/SimpleLine.png)

Lines can also be given more than 2 coordinates like this:

```python
l = Line(Point(100, 400), Point(300, 200), Point(700, 400)).draw(window)
```

![Example Screenshot 2](https://github.com/BhavyeMathur/goopylib/blob/master/Documentation/Objects/SimpleLine2.png)

There are a few arguments which you can customize in the Line object and here they are listed with what type the argument expects in brackets.  

1. `outline` - The colour of the line, see [Colours in Goopy!](https://github.com/BhavyeMathur/goopylib/wiki/Colours-in-Goopy!) (`Colour`)
2. `outline_width` - The width of the line in pixels (`int`)
3. `arrow` - The line can have an arrow on the front, back, or both sides. This parameter must be one of `None` (or `'none'`), `'both'`, `'first'`, `'last'` (`string` or `None`)

![Arrow Shape](https://github.com/BhavyeMathur/goopylib/blob/master/Documentation/Objects/ArrowTypes.png)

Just as an example, here is the code used to create the image above:

```python
from goopylib.imports import *
window = GraphWin("Test Window", width=800, height=800, autoflush=False)

Line(Point(100, 100), Point(400, 100), outline=BLACK).draw(window)
Line(Point(100, 150), Point(400, 150), outline=BLACK, arrow="first").draw(window)
Line(Point(100, 200), Point(400, 200), outline=BLACK, arrow="last").draw(window)
Line(Point(100, 250), Point(400, 250), outline=BLACK, arrow="both").draw(window)

Text(Point(250, 115), "No Arrow - 'none'", font_size=10).draw(window)
Text(Point(250, 165), "No Arrow - 'first'", font_size=10).draw(window)
Text(Point(250, 215), "No Arrow - 'last'", font_size=10).draw(window)
Text(Point(250, 265), "No Arrow - 'both'", font_size=10).draw(window)

while True:
    window.update_win()
```

4. `arrow_shape` - This defines the shape of the arrow (defaults to `(8, 10, 3)`) in the form `(d1, d2, d3)`

![Arrow Shape](https://github.com/BhavyeMathur/goopylib/blob/master/Documentation/Objects/ArrowShape.png)

from [anzeljg.github.io/rin2/book2/2405/docs/tkinter/create_line](https://anzeljg.github.io/rin2/book2/2405/docs/tkinter/create_line.html)

5. `arrow_scale` - This is `0.5` by default and controls how the arrow on the line scales as the width of the line increases. If it is `0.5`, the shape of the arrow will be scaled by `0.5 * outline_width`. If this is `0`, the arrow won't scale with the width. 
6. `capstyle` - This defines how the line looks at the start & end. This must be one of `round`, `butt`, or `projecting`.
7. `joinstyle` - This defines how the line joins with other segments. This must be one of `round`, `bevel`, or `miter`.

![Line Styles](https://github.com/BhavyeMathur/goopylib/blob/master/Documentation/Objects/LineStyle.png)

8. `cursor` - What cursor should be shown when the mouse hovers over the Line? see [Cursors in Goopy](https://github.com/BhavyeMathur/goopylib/wiki/List-of-Cursors)
9. `dash` - 
10. `style` - 