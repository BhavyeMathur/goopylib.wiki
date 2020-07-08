Colour is something that is very important to make a good looking application and so I've compiled a list of colours that Goopy provides by default and how can create your own. 

Goopy takes a large turn from libraries like Tkinter where the colour 'green' refers to the highly saturated ![rgb(0, 255, 0)](https://github.com/BhavyeMathur/goopylib/blob/master/Documentation/Colours/00ff00.png) or red being ![rgb(255, 0, 0)](https://github.com/BhavyeMathur/goopylib/blob/master/Documentation/Colours/ff0000.png). In truth, these colours look horrible and are very rarely useful while making applications.

## Colour Functions

Whenever I used Goopy for a project, I made sure to add good-looking colours to the colours.py file. Let's see how to make this simple program which I used for taking images of colours with text on them for this very Wiki:

```python
from goopylib.objects.imports import *
from goopylib.colours import *  # This is how you import colours

window = GraphWin("Test Window", width=150, height=110)

colour = ColourRGB(255, 0, 0)  # Set the colour here

Rectangle(Point(10, 10), Point(100, 30), outline_width=0, fill=colour).draw(window)
Text(Point(55, 20), text=colour, font_colour=WHITE, font_size=12, font_style="bold").draw(window)

while True:
    update(24)
```

Here you can replace the numbers inside ```ColourRGB(r, g, b)``` to anything between 0 & 255. But, perhaps you aren't familiar with RGB? Goopy also provides other colour formats that you can use:

```python
colour_rgb = ColourRGB(255, 0, 0)
colour_hex = ColourHex("#ff0000")
colour_cmyk = ColourCMYK(0, 100, 100, 0)
```

These will all give you the same results. Another function Goopy has is very simple - ```RandomColour()```. And it does exactly that! It gives you a random colour:

```python
rand_colour = RandomColour()
# or
rand_greyscale = RandomGreyscale()  # Gives a random grey colour
```

## Maths with Colours

## A List of Colours