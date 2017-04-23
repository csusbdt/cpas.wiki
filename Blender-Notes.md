## Reference

* [Blender API documentation](https://docs.blender.org/api/blender_python_api_current/)
  * [Operators - bpy.ops](https://docs.blender.org/api/blender_python_api_current/bpy.ops.html)
* [Blender Reference Manual](https://docs.blender.org/manual/en/dev/)
  * <s>[Blender Command Line](https://docs.blender.org/manual/en/dev/render/workflows/command_line.html)</s>
  * <s>[Blender Command Line Arguments](https://docs.blender.org/manual/en/dev/advanced/command_line/arguments.html)</s>
  * [Blender Python Console](https://docs.blender.org/manual/en/dev/editors/python_console.html)
* [Blender Hot Keys](https://en.wikibooks.org/wiki/Blender_3D:_HotKeys/All)
* [Tips and Tricks](https://docs.blender.org/api/blender_python_api_2_59_2/info_tips_and_tricks.html)

|  hot key | action                        |
|----------|-------------------------------|
| SHIFT-F4 | select Console view           |
| SHIFT-F5 | select 3D view                |
| SHIFT-F9 | select Outliner view          |
| F12      | render (what the camera sees) |
| Alt-P    | render animation              |


## Blend-files

There is a concern I read about in
[Data System > Relative Paths](https://docs.blender.org/manual/en/dev/data_system/files/relative_paths.html)
that may force us to use Blend-files:

> You cannot enter relative paths into a new untitled blend-file; save it before linking to external files.

My concern is that if we use relative paths in our code to refer to linked resources (images, models, etc.),
then we need to save the Blender's state as a Blend-file.
I'm guessing that this sets a current location internally.
It's possible to set this current location using Python;
I need to do more research on this.

One result is that when you relocate the Blend-file, you need to use the _Save As_ function to store the file
in the new location.  When you do this, select _Remap Relative_ to relocate a blend-file relative to its linked resources.

## Running scripts

To run an external file from the Blender Python console:

~~~
filename = "/full/path/to/myscript.py"
exec(compile(open(filename).read(), filename, 'exec'))
~~~

This was taken from [Tips and Tricks](https://docs.blender.org/api/blender_python_api_2_59_2/info_tips_and_tricks.html).

## Rendering video, frame handler approach

Here is my solution for generating video completely from script
that does animation by moving scene objects before each frame is captured.
I developed this code from
[Python Driven Animation](http://blenderscripting.blogspot.com/2012/09/python-driven-animaion.html),
which explains how to register a _frame_change_ event handler to move objects prior to the rendering of each frame.

_anim3.py:_

~~~
import bpy
import subprocess

cube = bpy.data.objects['Cube']
cube.location.x = -3

scene = bpy.data.scenes['Scene']

# Make the animation 3 seconds in duration.
scene.frame_end = scene.render.fps * 3

scene.render.filepath = '//temp/'

data_context = {"blend_data": bpy.context.blend_data, "scene": scene}

def my_handler(scene):
    # Move cube one unit in the positive X direction per second.
    cube.location.x = cube.location.x + 1 / scene.render.fps

bpy.app.handlers.frame_change_pre.append(my_handler)

bpy.ops.render.render(data_context, animation=True)
subprocess.run(["""
ffmpeg  -f image2           \
        -pattern_type glob  \
        -framerate 30       \
        -i 'temp/*.png'     \
        -s 720x480          \
        -y                  \
        -pix_fmt yuv420p    \
        anim3.mp4
"""], shell=True, check=True)
~~~

I wrote the following script to run _anim3.py_ and on success
open the generated animation file.

~~~
rm -f anim4.mp4
rm -f temp/*.png

/Applications/blender.app/Contents/MacOS/blender -b --python-exit-code 1 -P anim3.py

if [$? -eq "0"]; then
    open anim3.mp4
else
    exit 1
fi
~~~

## Rendering video, key frame approach

I developed the following script to show one way to generate animation by setting key frames.
The script depends on a help module that I also wrote and which follows this code.

_anim1.py:_
~~~
import bpy
import helper

helper.setup()

# Create scene.
cube = bpy.data.objects['Cube']

# Make the animation 3 seconds.
scene = bpy.context.scene
scene.render.fps = 30
scene.frame_start = 1
scene.frame_end = 90

# Create first key frame.
cube.location = [-3, 0, 0]
cube.keyframe_insert(data_path="location", frame=1)
cube.location = [3, 0, 0]
cube.keyframe_insert(data_path="location", frame=90)

helper.render()
~~~

Here is the helper module.

_helper.py:_

~~~
import bpy
import subprocess

scene = bpy.context.scene

def setup():
        subprocess.run(["rm -f temp/*"], shell=True, check=True)

def render():
    scene.render.filepath = '//temp/'
    bpy.ops.render.render(animation=True)
    cmd = """
        ffmpeg  -f image2           \
                -pattern_type glob  \
                -framerate 30       \
                -i 'temp/*.png'     \
                -s 720x480          \
                -y                  \
                -pix_fmt yuv420p    \
                anim.mp4
    """
    subprocess.run([cmd], shell=True, check=True)
~~~

The argument `-pix_fmt yuv420p` is needed to produce video playable in OS X.
See the answer to [this question](https://apple.stackexchange.com/questions/166553/why-wont-video-from-ffmpeg-show-in-quicktime-imovie-or-quick-preview).

I created the following script to run the anim1.py script,
ues ffmpeg to convert the resulting images to a video file,
and then open the resulting video for rendering.

_anim1.sh:_
~~~
rm -f anim.mp4
rm -f temp/*.png

export PYTHONPATH=.:$PYTHONPATH

/Applications/blender.app/Contents/MacOS/blender -b --python-exit-code 1 -P anim1.py

if [ $? -eq "0" ]; then
    open anim.mp4
fi
~~~

## Video lectures on Python Blender

* [Intro to Python Scripting in Blender - Boston Meetup Workshop](https://www.youtube.com/watch?v=KNa5kJd2Epo)

## Operators

Note: operators return [sets](https://docs.python.org/2/library/sets.html).

* [Operators - bpy.ops](https://docs.blender.org/api/blender_python_api_current/bpy.ops.html)
* [bpy.ops.object](https://docs.blender.org/api/blender_python_api_current/bpy.ops.object.html)

## Other

The page [Scripting and Extending Blender](https://docs.blender.org/manual/en/dev/advanced/scripting/index.html)
contains links to video tutorials on scripting Blender.

Must check out the [Blender Add-ons Catalog](https://wiki.blender.org/index.php/Extensions:2.6/Py/Scripts);
it contains scripts to add geometry and do other interesting things.

Problem: Render text or a simple cube from the command line.
Use [Halo Rendering](https://docs.blender.org/manual/en/dev/render/blender_render/materials/special_effects/halo.html).

Problem: Create an animation that involves [Text](https://docs.blender.org/manual/en/dev/modeling/texts/index.html).

Make note of [Python Errors](https://docs.blender.org/manual/en/dev/troubleshooting/python.html).

see https://caretdashcaret.com/2014/09/30/how-to-select-an-object-in-blender-using-the-api/

[here](https://blender.stackexchange.com/questions/6082/rendering-into-video-with-blender-in-python-frames-to-video).

Also, look at [Blender Scripts Cookbook](https://wiki.blender.org/index.php/Dev:Py/Scripts/Cookbook).

