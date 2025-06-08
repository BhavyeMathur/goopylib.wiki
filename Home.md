# WARNING

This documentation is an archived version of the documentation for goopylib v1 which was written back when I was a far less capable programmers. Please find the docs for v2 (the library you should be using!) [here](https://goopylib.readthedocs.io/en/latest/index.html).

---

<br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br><br>

# Documentation

I have tried to make this documentation as comprehensive and easy to understand as I could. If there are any questions, feel free to mail me at the address provided in the footer or post an issue on the issues tab. 

Let's start by importing goopylib into our code. There are quite a few ways to do this:

```python
from goopylib.imports import *  # Imports Everything in the Package
```

However, you may not need to use everything in goopylib. In which case, you can import all the important objects like so:
```python
# Imports all GraphicsObjects, and the Point & Window class. 
from goopylib.objects.imports import *  # Omits the Maths, Sound, & Physics subpackages as well as styles & colours
```

If you need access to certain subpackages, these can be used:

```python
from goopylib.math.imports import *  # Everything from goopylib subpackages
from goopylib.sound.imports import * 
from goopylib.physics.imports import *
```

Next, look at how you create a [window](https://github.com/BhavyeMathur/goopy/wiki/Window:-A-Graphics-Window) with goopylib.

## Graphics Objects

This graphics library is object-orientated and is divided into the classes linked to below. I categorize these classes into 3 sections: Primitive, Compound, and Other. Primitive classes are the most basic classes; all the compound classes require them to work. These would include the most basic geometrical shapes like Polygons & Ellipses and slightly more complex widgets and objects such as Images & Entries. 

The Compound classes, as their name suggest, are made from 1 or more Primitive class. Take Buttons - you can make a button from any Primitive class. Do you want to make a polygon a button? a circle? an image? go ahead. Similarly, for classes like the Checkbox & Radiobuttons, you can either supply a Primitive object and create a Checkbox or Radiobutton out of them... or you could also supply a Button!

The other classes aren't exactly Graphics Objects, they just sort of help with creating the Graphics Objects. This would include the Window class which helps you draw objects on top, or the Point class which helps you position objects. 

### Primitive Classes

* [GraphicsObject](https://github.com/BhavyeMathur/goopy/wiki/GraphicsObject:-The-Mother-of-All) - This is a general class for all primitive-objects.
* [Rectangle](https://github.com/BhavyeMathur/goopy/wiki/Rectangles:-Just-2D-Boxes) - This class lets you create, you guessed it, rectangles & squares.
* [Oval](https://github.com/BhavyeMathur/goopy/wiki/The-Circle-&-Oval-Classes) - A class for creating ellipses.
* [Circle](https://github.com/BhavyeMathur/goopy/wiki/The-Circle-&-Oval-Classes) - A child class of the oval to create circles.
* [Polygon](https://github.com/BhavyeMathur/goopy/wiki/Need-more-Vertices%3F-Polygons!) - Create shapes with more vertices!
* [Line](https://github.com/BhavyeMathur/goopylib/wiki/Lines-&-Curved-Lines!) - Create Lines!
* [Arc](https://github.com/BhavyeMathur/goopylib/wiki/Arcs-&-Solid-Arcs!) - Create Arcs!
* [Image](https://github.com/BhavyeMathur/goopy/wiki/The-Image-Class) - Built on top of PIL.
* [Text](https://github.com/BhavyeMathur/goopy/wiki/This-is-Text) - Use this to add text to your application and customize the font, colour, style, and more!
* [Entry](https://github.com/BhavyeMathur/goopy/wiki/Entries-for-User-Inputs) - Need an input from the user? Use this.

### Compound Classes

* [Button](https://github.com/BhavyeMathur/goopy/wiki/Push-the-Buttons) - Makes the work of creating and animating a Button easy.
* [CheckBox](https://github.com/BhavyeMathur/goopy/wiki/Checkboxes:-Checks-&-Boxes) - Adding a settings page? You can add Checkboxes!
* [CycleButton](https://github.com/BhavyeMathur/goopy/wiki/The-Cycle-Button) - Unlike the Checkbox, These give you more than 2 states.
* [RadioButton](https://github.com/BhavyeMathur/goopy/wiki/The-Radio-Button) - Perfect for Multiple Choice Selection related functions.
* [SlideBar](https://github.com/BhavyeMathur/goopy/wiki/Sliding-the-Bar) - Create a modern-looking Slider to take input from the user!

### Other Classes

* [Window](https://github.com/BhavyeMathur/goopy/wiki/Window:-A-Graphics-Window) - This creates a window for you to draw the other objects on
* [Point](https://github.com/BhavyeMathur/goopy/wiki/Make-a-Point-Please!) - This helps position the objects on the window

## Lists of Options: 

There are a lot of options that you can specify in Goopylib and so, to make it easier for everyone to get an idea of what they are, here is some documentation containing examples and lists of options:

* [Mouse Cursors](https://github.com/BhavyeMathur/goopy/wiki/List-of-Cursors)
* [Colours in Goopylib](https://github.com/BhavyeMathur/goopylib/wiki/Colours-in-Goopylib!)

But, goopylib is not limited to just this. This next part might not be for everyone, but if you ever require vector graphic functions or easing for your animations, goopylib provides mathematical functions for help with animations and vector graphics:

## Mathematical Functions

* [Easing Functions](https://github.com/BhavyeMathur/goopylib/wiki/Easing-Functions)
* [Bezier Curves](https://github.com/BhavyeMathur/goopylib/wiki/Bezier-Curve-Function)
* [B-Splines](https://github.com/BhavyeMathur/goopylib/wiki/B-Spline-Curves)

* [Polygon Triangulation]
* [Interpolation Functions]

## Sounds in Goopylib

* [Sound Class]


***


# goopylib Contribution Notes

### goopylib.objects
### goopylib.math
### goopylib.sound
### goopylib.applications
### goopylib.sound

### goopylib

* [colours.c](https://github.com/BhavyeMathur/goopylib/wiki/Contribution-Notes:-colours.c)