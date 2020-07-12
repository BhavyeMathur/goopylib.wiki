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
4. `arrow_shape` - This defines the shape of the arrow (defaults to `(8, 10, 3)`)

![Arrow Shape](https://github.com/BhavyeMathur/goopylib/blob/master/Documentation/Objects/ArrowShape.png)

from [anzeljg.github.io/rin2/book2/2405/docs/tkinter/create_line](https://anzeljg.github.io/rin2/book2/2405/docs/tkinter/create_line.html)

5. `arrow_scale`
6. `capstyle`
7. `joinstyle`
8. `cursor`
9. `dash`