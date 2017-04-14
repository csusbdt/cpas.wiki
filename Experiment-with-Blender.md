## Install

[Install Blender](https://docs.blender.org/manual/en/dev/getting_started/installing/index.html).

Look at [Blender Reference Manual](https://docs.blender.org/manual/en/dev/), which is the top-level starting point of the Blender documentation.

I studied [Blender Command Line](https://docs.blender.org/manual/en/dev/advanced/command_line/index.html).  The following are my notes.

We can write to the console window from inside Python scripts.

Here is an example of using the command line to render an animation.

~~~
blender --background --enable-autoexec myanim.blend --render-anim
~~~

The _--enable-autoexec_ option will run initialization scripts in myanim.blend.

NOTE: Argument order on the Blender command line is significant.  See documentation on this.

I would like to define an Application Template to use when creating scripting projects.  See [Application Templates](https://docs.blender.org/manual/en/dev/advanced/app_templates.html) for more info.  Not sure I will get to this.

CONTINUE FROM HERE

## [Scripting & Extending Blender](https://docs.blender.org/manual/en/dev/advanced/scripting/index.html)

## [Modeling](https://docs.blender.org/manual/en/dev/modeling/index.html) Read partially.

## [Data System](https://docs.blender.org/manual/en/dev/data_system/index.html) Read more carefully.

[Introduction](https://docs.blender.org/manual/en/dev/data_system/introduction.html)

The Blender UI includes an Outliner editor that lets you view the hierarchical structure of the blend-file.
Various data such as images can be _packed_ in a blend-file.
Most data in a blend-file is in a _data-block_ although some data is not such as bones, sequence strips and vertex groups.
Use custom property to store arbitrary data in data-blocks, bones, sequence strips.

[Scenes](https://docs.blender.org/manual/en/dev/data_system/scenes/index.html)

Scene properties:

* camera -- currently selected camera
* background -- true if the scene will be used as a background to another scene
* active clip -- not sure what this is

I read [Opening Files](https://docs.blender.org/manual/en/dev/data_system/files/open.html) but have no notes.

From [Relative Paths](https://docs.blender.org/manual/en/dev/data_system/files/relative_paths.html):

You cannot enter relative paths into a new untitled blend-file. Save it before linking to external files.

From the _Save As_ function, you have the option to select _Remap Relative_ to relocate a blend-file relative to its linked resources.

TODO: Continue from [Importing and Exporting Files](https://docs.blender.org/manual/en/dev/data_system/files/import_export.html).

## [Command Line](https://docs.blender.org/manual/en/dev/advanced/command_line/index.html)

Read [Introduction](https://docs.blender.org/manual/en/dev/advanced/command_line/introduction.html)
to learn how to run Blender from the command line.
On my Mac, I launched Blender from the command line with the following command.

~~~
/Applications/blender.app/Contents/MacOS/blender
~~~

Note that the above command I used is different than the example shown in the Blender documentation.  You may need to similarly adjust what you read in the documentation.

From [Command Line Arguments](https://docs.blender.org/manual/en/dev/advanced/command_line/arguments.html) take careful notice of the [Argument Order](https://docs.blender.org/manual/en/dev/advanced/command_line/arguments.html#argument-order) section.

Study [Scripting and Extending Blender](https://docs.blender.org/manual/en/dev/advanced/scripting/index.html).

_Optional Assignment:_ Create an [Application Template](https://docs.blender.org/manual/en/dev/advanced/app_templates.html) that is used with your scene generation code.

Make note of [Python Errors](https://docs.blender.org/manual/en/dev/troubleshooting/python.html).

Use the [Glossary](https://docs.blender.org/manual/en/dev/glossary/index.html) as needed.
