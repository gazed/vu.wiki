1. [Shaders](#shaders)
1. [Models](#models)
   * [Materials](#materials)
   * [Animated Models](#animated)
1. [Textures](#textures)
1. [Fonts](#fonts)
1. [Audio](#audio)

Assets are elements of a 3D program that are mainly created using 3rd party
standalone tools. There are many types of assets each with many different tools.
For example, common assets needed by a 3D program are:

* Images. Created using [Gimp](https://www.gimp.org)
* Models. Created using [Blender](https://www.blender.org)
* Bitmap fonts. Created with [BmFont](http://www.angelcode.com/products/bmfont)
* Audio. Created with [Audacity](http://www.audacityteam.org)

Additionally there are many different file formats for each type of asset as
can be seen from the open source asset import library [assimp](http://assimp.sourceforge.net).
Currently the vu engine implments a subset of all possible asset file formats.

The vu engine looks for assets as files on disk. By convention asset files are
grouped as follows:
```
   $HOME/go/src/(your project) :: Go code (eg: *.go files).
      |--- audio               :: Audio assets (eg: .wav files).
      |--- images              :: Image assets (eg: .png files).
      |--- models              :: Vertex, Material, and Animation assets (eg: .obj files).
      |--- source              :: Text file assets (eg: .vsf, .fsh shader files).
```

Finding assets is handled by `vu/load/locator.go`. It has a map of files extension
types and the default subdirectory.
```go
    l.dirs = map[string]string{ // default directories for file locations.
        "OBJ":  "models",
        "IQM":  "models",
        "MTL":  "models",
        "WAV":  "audio",
        "TXT":  "source",
        "VSH":  "source",
        "FSH":  "source",
        "FNT":  "source",
        "JSON": "source",
        "PNG":  "images",
    }
```

These mappings can be over-ridden using the Dir method on the asset
[Locator](https://godoc.org/github.com/gazed/vu/load#Locator) interface.

## Shaders <a name="shaders" />

Shaders are programs that run on the graphics card (GPU, Graphics Processing Unit).
The GPU is separate from the CPU that the Go code runs on.
See the section on [shaders](Shaders) for more details.

Shader assets are comprised of 2 different text files:

* `source/name.vsh`  # Vertex shader code. A program that runs for each models vertex.
* `source/name.fsh`  # Fragment shader code. A program that runs for each pixel on the screen.

The vu engine has some [built in shaders](https://github.com/gazed/vu/blob/master/shader.go)
available These can be overridden by placing `shader_name.fsh, shader_name.vsh` files
in the projects `source` directory.

Currently the vu engine supports [glsl](https://en.wikipedia.org/wiki/OpenGL_Shading_Language)
shader programs for [OpenGL](https://www.opengl.org).

## Models <a name="models" />

Models use a set of verticies to describe a shape. A vertex is a point in space.
Three different verticies form a triangle. A complex model is formed from many
triangles. For example a cube needs 8 verticies, shown below as an the `OBJ`
file. Note that each "v" is a vertex, which are used in the cubes 12 triangles,
labelled "f" for faces, 2 triangles for each side of the cube.
```
o cube
v  0.5 -0.5 -0.5
v  0.5 -0.5  0.5
v -0.5 -0.5  0.5
v -0.5 -0.5 -0.5
v  0.5  0.5 -0.5
v  0.5  0.5  0.5
v -0.5  0.5  0.5
v -0.5  0.5 -0.5
vt 0.0 0.0
vt 1.0 0.0
vt 0.0 1.0
vt 1.0 1.0
vn  0.0 -1.0  0.0
vn  0.0  1.0  0.0
vn  1.0  0.0  0.0
vn  0.0  0.0  1.0
vn -1.0  0.0  0.0
vn  0.0  0.0 -1.0
s off
f 1/4/1 2/2/1 3/1/1
f 1/4/1 3/1/1 4/3/1
f 5/1/2 8/3/2 7/4/2
f 5/1/2 7/4/2 6/2/2
f 1/2/3 5/4/3 6/3/3
f 1/2/3 6/3/3 2/1/3
f 2/2/4 6/4/4 7/3/4
f 2/2/4 7/3/4 3/1/4
f 3/2/5 7/4/5 8/3/5
f 3/2/5 8/3/5 4/1/5
f 5/3/6 1/1/6 4/2/6
f 5/3/6 4/2/6 8/4/6
```
Models often specify other data like normals or texture mapping information,
generally per face or vertex. More OBJ details are available in
the [OBJ specification](http://www.martinreddy.net/gfx/3d/OBJ.spec)
The vu engine implements the portion of the `.OBJ` specification for
models that use triangles.

See the section on [models](Models) for more details.

### Materials <a name="materials" />

Materials specify color and attributes that affect how a model is rendered.
The vu engine supports the `.MTL` file format that is closely related to
the `.OBJ` file format.

### Animated Models <a name="animated" />

Animated models are vertex based models with additional animation data used
to move the vertex positions over time. Animation data can be comprised of multiple
animations and it is the reponsibility of the code to play the right animation
in response to user input.

The vu engine currently supports [`.IQM`](http://sauerbraten.org/iqm/) animated
model files. IQM is a binary format and describes the model verticies in addition
to the animation data. There is an IQM plugin available to export animated models
from Blender.

## Textures <a name="textures" />

Textures are 2D images: photos, or art. Textures are used either by themselves,
when displaying a picture in a 3D scene, or as wrappings, adding color to models
or other 3D surfaces. One texture file can hold many textures, for example the
image for each letter in a bit-mapped font can be stored in one texture file.

The vu engine currently supports `.PNG` texture asset files.
See the section on [textures](Textures) for more details.

## Fonts <a name="fonts" />

Fonts are called bitmapped fonts when displaying 2D text.
Part of what an engine does is take the text you want displayed and turn it into
an displayable image. This means taking a bitmapped image for each character in
a string and displaying them side by side. It does this using information from 2
different asset files:

* `source/name.fnt` : holds information of where to find each character in a font atlas. 
* `images/name.png` : the font atlas with bit images of each character.

The vu engine currently supports [BmFont](http://www.angelcode.com/products/bmfont)
`.fnt` geneated asset files.
See the section on [strings](Strings) for more details.

## Audio <a name="images" />

Audio is played using [OpenAL](https://www.openal.org). This allows sounds to be
played in a virtual space with a position for the sound and a position for the
listener. Sounds closer to the listener, in the virtual space, will be louder.

The vu engine currently supports `.WAV` audio files.
See the section on [audio](Audio) for more details.
