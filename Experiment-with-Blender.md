## Reference

* [Blender API documentation](https://docs.blender.org/api/blender_python_api_current/)
  * [Operators - bpy.ops](https://docs.blender.org/api/blender_python_api_current/bpy.ops.html)
* [Blender Reference Manual](https://docs.blender.org/manual/en/dev/)
  * [Blender Command Line](https://docs.blender.org/manual/en/dev/render/workflows/command_line.html)
  * [Blender Command Line Arguments](https://docs.blender.org/manual/en/dev/advanced/command_line/arguments.html)
  * [Blender Python Console](https://docs.blender.org/manual/en/dev/editors/python_console.html)
* [Blender Hot Keys](https://en.wikibooks.org/wiki/Blender_3D:_HotKeys/All)

## Installation

[Install Blender](https://docs.blender.org/manual/en/dev/getting_started/installing/index.html).

Read [Advanced > Command Line > Introduction](https://docs.blender.org/manual/en/dev/advanced/command_line/introduction.html)
to learn how to run Blender from the command line.
On my Mac, I launched Blender from the command line with the following command.

~~~
/Applications/blender.app/Contents/MacOS/blender
~~~

If you are running under Mac OS X, then you can create an alias to allow easier access to blender from the command line.
One way to do this is add the following to _.bash_profile_ in your home directory.

~~~
alias blender=/Applications/blender.app/Contents/MacOS/blender
~~~ 

Note that the above command I used is different than the example shown in the Blender documentation.  You may need to similarly adjust what you read in the documentation.

Take careful notice of [Argument Order](https://docs.blender.org/manual/en/dev/advanced/command_line/arguments.html#argument-order)
when running Blender from the command line.

## Get familiar with the documentation

Spend some time with the Blender documentation to get a better idea about what Blender
can do and how it works.

* [Blender Reference Manual](https://docs.blender.org/manual/en/dev/index.html)

When working inside Blender's application window,
it's helpful to know a few hot keys.

* [Blender Hot Keys](https://en.wikibooks.org/wiki/Blender_3D:_HotKeys/All)

## Experiment with the Blender user interface

Start Blender and look around.
Read pieces of the Blender documentation.
We won't need to know much about how to use Blender through its user interface
because we will use Blender primarily through its application programming interface (API).
We will focus on using the Blender API to generate 3D visualizations.
We will access the functionality of the API by submitting Python scripts to an instance of Blender
primarily running as a background process, that is, without an application window.

When you start Blender, you see a scene that contains a cube, camera and light source.
We will use this as our starting point for a series of experiments.

In these experiments, the following hot key sequences will be useful.

|  hot key | action                        |
|----------|-------------------------------|
| SHIFT-F4 | select Console view           |
| SHIFT-F5 | select 3D view                |
| SHIFT-F9 | select Outliner view          |
| F12      | render (what the camera sees) |

Inside Blender, press F12 to render the current view.
Press ESCAPE to exit the render view.

Continue to experiment as follows.
Have your mouse anywhere inside the large view pane and then
press SHIFT-F4 to change the view to the Python console.
Press SHIFT-F5 to change back to the 3D view.

Press SHIFT-F9 to go into the Outliner view.
(Make sure the mouse pointer is inside of the panel you want the Outliner
view to appear in.)
Experiment by selecting other objects in the scene, such as the camera or the lamp.
After selecting a different object, press SHIFT-F5 to go to 3D view.
Observe how the selection has changed.
The Outliner view provides a hierarchical view of the contents of the current scene.

## Experiment with Blender's Python console

Run the following code from the Python console to move the cube
by 3 units in the positive X direction.

~~~
bpy.data.objects['Cube'].location.x = 3
~~~

Notice how the cube has been moved.
Press F12 to render the camera view again and notice again that the cube has been moved.

Now do the following experiment to understand how object locations can be viewed and changed
from the Blender's user interface.
Make sure that the cube is the currently selected object (the _active object_).
Switch to 3D view and look at the tabbed panels to the left of the area.
Make sure the Tools tab is selected.
Under Transform, click on the Translate button.
Observe the X, Y and Z values that are displayed for the object translation.
Experiment with changing these values.

__TODO:__

To become familiar with other operations you can perform in code,
see [Operators (bpy.ops)](https://docs.blender.org/api/blender_python_api_current/bpy.ops.html).

## Blend-files

A Blend-file is a Blender data file that stores a collection of scenes
and possibly other objects.
When you start Blender, a default Blend-file is automatically loaded.
However, it doesn't yet refer to a saved file.
You can think of it as Blender's current state.
You won't need to work with saved Blend-files at this point,
but if you ever do, the state of Blender can be saved to and read from a Blend-file.

But there is a concern I read about in
[Data System > Relative Paths](https://docs.blender.org/manual/en/dev/data_system/files/relative_paths.html)
that may force us to use Blend-files:
_You cannot enter relative paths into a new untitled blend-file; save it before linking to external files._
My concern is that if we use relative paths in our code to refer to linked resources (images, models, etc.),
then we need to save the Blender's state as a Blend-file.
I'm guessing that this sets a current location internally.
It's possible to set this current location using Python;
I need to do more research on this.

One result is that when you relocate the Blend-file, you need to use the _Save As_ function to store the file
in the new location.  When you do this, select _Remap Relative_ to relocate a blend-file relative to its linked resources.

## Experiment with the command line

Now let's see if we can move the cube from the command line.
Create file _cube.py_ with the following contents.

~~~
import bpy

cube = bpy.data.objects['Cube']
cube.location.x = 3

bpy.data.scenes['Scene'].render.filepath = 'cube.png'
bpy.ops.render.render(write_still=True)
~~~

Try to analyze the code to see what it is doing.
Observe its effects when run from the command line as follows.

~~~
blender -b -P cube.py
~~~

This will generate an image file _cube.png_ that shows the scene as rendered through the camera,
which is a grey box moved from its original location.
This is the view you saw inside Blender when pressing F12.

To prepare yourself for eventual problems, repeat the above experiment 
with a syntax error in the code.
For example, change `import bpy` to `import xbpy` and then try to run the code.
Notice how the error is reported to you.
You will have errors in your code in the future
so doing this experiment will show you how these types of errors are reported.

## Trouble-shooting code

When a script has errors, we need a way to inspect the code within it at different points of execution.
If we were running code in an integrated development environment (IDE) such as Visual Studio and XCode,
we would be able to set break points to pause program execution.
When execution is paused, we can inspect the state of variables or even change their values
before resuming execution.

Similar to setting break points in an IDE, we can enter into interactive mode at any point in our code.

I found this approach described in [Tips and Tricks](https://docs.blender.org/api/blender_python_api_2_59_2/info_tips_and_tricks.html).
Here is an example of how to pause a script to let the user execute Python code.

~~~
import bpy
cube = bpy.data.objects['Cube']
cube.location.x = 3

import code
namespace = globals().copy()
namespace.update(locals())

# Enter interactive mode; press Ctrl-D to terminate.
code.interact(local=namespace)  

bpy.data.scenes['Scene'].render.filepath = 'cube.png'
bpy.ops.render.render(write_still=True)
~~~

When you run this script, try setting the x coordinate back to 0
and set the z coordinate to 2 (moves the cube up).
Press Ctrl-D to end interactive mode.
Verify that the image shows the cube in the new location.

_Optional setup:_

It's possible to go further in this direction by
[building Python as a module](https://wiki.blender.org/index.php/User:Ideasman42/BlenderAsPyModule).
Doing this will allow you to run your code inside of an IDE that allows break points,
code completion, etc.
If I were to try to set this up, I would do a _local install_ of Python 3.5 to separate it from
the non-local installation of Python, which has a different version.
Then, I would access this version of Python through the virtual environment mechanism.
See [[Working in a Python3 Virtual Environment]] to set this up.

However, building Blender as a Python module is not covered in the course.
This is an optional activity.

---

__TODO: RESTART FROM HERE__

The page [Scripting and Extending Blender](https://docs.blender.org/manual/en/dev/advanced/scripting/index.html)
contains links to video tutorials on scripting Blender.

Must check out the [Blender Add-ons Catalog](https://wiki.blender.org/index.php/Extensions:2.6/Py/Scripts);
it contains scripts to add geometry and do other interesting things.

Problem: Render text or a simple cube from the command line.
Use [Halo Rendering](https://docs.blender.org/manual/en/dev/render/blender_render/materials/special_effects/halo.html).

_Optional Assignment:_ Create an [Application Template](https://docs.blender.org/manual/en/dev/advanced/app_templates.html) that is used with your scene generation code.

Problem: Create an animation that involves [Text](https://docs.blender.org/manual/en/dev/modeling/texts/index.html).


Make note of [Python Errors](https://docs.blender.org/manual/en/dev/troubleshooting/python.html).

The following are notes I took from 
[Data System > Introduction](https://docs.blender.org/manual/en/dev/data_system/introduction.html).

* The Blender UI includes an Outliner editor that lets you view the hierarchical structure of the blend-file.
* Various data such as images can be _packed_ in a blend-file.
* Most data in a blend-file is in a _data-block_ although some data is not, such as bones, sequence strips and vertex groups.

see https://caretdashcaret.com/2014/09/30/how-to-select-an-object-in-blender-using-the-api/