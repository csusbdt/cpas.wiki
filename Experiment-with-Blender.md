## Reference

* [Blender API documentation](https://docs.blender.org/api/blender_python_api_current/)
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
| F12      | render (what the camera sees) |

Inside Blender, press F12 to render the current view.
Press ESCAPE to exit the render view.

Continue to experiment as follows.
Have your mouse anywhere inside the large view pane and then
press SHIFT-F4 to change the view to the Python console.
Press SHIFT-F5 to change back to the 3D view.

Run the following code from the Python console to move the cube
by 3 units in the positive X direction.

~~~
bpy.data.objects['Cube'].location.x = 3
~~~

Notice how the cube has been moved.
Press F12 to render the camera view again and notice again that the cube has been moved.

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

<!--

__HERE__


## Blender Command Line -- OMIT

From the command line, run the following to produce the first frame
of animation (frame 0) as seen through the camera.

~~~
blender -b -o //#.png -f 0
~~~

This command will generate an image file named _0.png_ in the current directory.
The `-o` argument tells Blender how to name the image file and where to store it.
The leading `//` tells Blender that the pathname should be considered relative
to the current directory.  The single has mark `#` tells Blender that you want
to use a single digit from the frame number in the file name.  The `.png` tells
Blender what to append onto the frame number when forming the name.
The result is a file named _0.png_ because we specified frame number 0 with the argument `-f 0`.

After running the command, verify that this file is an image of the default cube that Blender creates
when it is started without a Blend-file.

The `-b` in the command specifies that Blender is to run in the background.
In other words, the command will not open the Blender application Window.

To better understand Blender's command line operation, read the following.

* [Command Line](https://docs.blender.org/manual/en/dev/advanced/command_line/index.html)
* [Docs » Render » Workflows » Command Line](https://docs.blender.org/manual/en/dev/render/workflows/command_line.html)

The above command uses the blender render engine; try the following to see the results with the Cycles render engine.

~~~
blender -b -o //#.png --engine CYCLES -f 0
~~~

Note that the argument order on the Blender command line is significant.
Try to run the above commands with the arguments in a different order and observe the result.
For example, the following command saves the image file in a temporary directory that is not under
the current directory because the `-o //#.png` argument comes after the argument specifying the
frame number `-f 0`.

~~~
blender -b -f 0 -o //#.png
~~~







__TODO: RESTART FROM HERE__

I'm reading [Scripting and Extending Blender](https://docs.blender.org/manual/en/dev/advanced/scripting/index.html)
and thinking about going through a video tutorial.

Must check out the [Blender Add-ons Catalog](https://wiki.blender.org/index.php/Extensions:2.6/Py/Scripts);
it contains scripts to add geometry and do other interesting things.




__New challenge:__ write a script that turns on halo rendering for the box.


Problem: Render text or a simple cube from the command line.
Use [Halo Rendering](https://docs.blender.org/manual/en/dev/render/blender_render/materials/special_effects/halo.html).


The following is an example of rendering an animation from the command line.

~~~
blender --background --enable-autoexec myanim.blend --render-anim
~~~

The _--enable-autoexec_ option will run initialization scripts in myanim.blend.





The next thing I read was [Data System](https://docs.blender.org/manual/en/dev/data_system/index.html).

The following are notes I took from 
[Data System > Introduction](https://docs.blender.org/manual/en/dev/data_system/introduction.html).

* The Blender UI includes an Outliner editor that lets you view the hierarchical structure of the blend-file.
* Various data such as images can be _packed_ in a blend-file.
* Most data in a blend-file is in a _data-block_ although some data is not, such as bones, sequence strips and vertex groups.
* Use custom properties to store arbitrary data in data-blocks, bones, sequence strips.

The following are notes I took from
[Data System > Scenes](https://docs.blender.org/manual/en/dev/data_system/scenes/index.html)

The scene properties that may be relevant to our problem include the following.

* camera - currently selected camera
* background - true if the scene will be used as a background to another scene
* active clip - not sure what this is

The following are notes I took from
[Data System > Relative Paths](https://docs.blender.org/manual/en/dev/data_system/files/relative_paths.html).

You cannot enter relative paths into a new untitled blend-file; save it before linking to external files.

From the _Save As_ function, you have the option to select _Remap Relative_ to relocate a blend-file relative to its linked resources.




_Optional Assignment:_ Create an [Application Template](https://docs.blender.org/manual/en/dev/advanced/app_templates.html) that is used with your scene generation code.

Make note of [Python Errors](https://docs.blender.org/manual/en/dev/troubleshooting/python.html).

Use the [Glossary](https://docs.blender.org/manual/en/dev/glossary/index.html) as needed.

Do a cursory reading of [Modeling](https://docs.blender.org/manual/en/dev/modeling/index.html).

Problem: Create an animation that involves [Text](https://docs.blender.org/manual/en/dev/modeling/texts/index.html).

Do a cursory reading of [Painting and Sculpting](https://docs.blender.org/manual/en/dev/sculpt_paint/index.html).
Read the overview paragraph of the [Introduction to Sculpting](https://docs.blender.org/manual/en/dev/sculpt_paint/sculpting/introduction.html).

Do a cursory reading of Read [Render](https://docs.blender.org/manual/en/dev/render/index.html).

-->
