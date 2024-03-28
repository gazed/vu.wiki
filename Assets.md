1. [Shaders](#shaders)
1. [Models](#models)
   * [Materials](#materials)
   * [Animated Models](#animated)
1. [Textures](#textures)
1. [Fonts](#fonts)
1. [Audio](#audio)

Assets are parts of 3D models created using 3rd party standalone tools.
For example, common assets needed by a 3D program are:

* Images. Created using [Krita](https://krita.org)
* Models. Created using [Blender](https://www.blender.org)
* Bitmap fonts. Created with [BMTool](https://github.com/topics/bitmap-font-generator)
* Audio. Created with [Audacity](http://www.audacityteam.org)

Additionally there are many different file formats for each type of asset as
can be seen from the open source asset import library [assimp](http://assimp.sourceforge.net).
Currently the vu engine implments a subset of the possible asset file formats.

By default the vu engine looks for assets in a top level assets folder 
with subdirectories as follows:
```
 .../(vu-project)/assets    :: Go code (eg: *.go files).
                  └ audio   :: Audio assets (eg: .wav files).
                  └ data    :: Data files (eg: yaml or json). 
                  └ fonts   :: Font map data. 
                  └ images  :: Image assets (eg: .png files).
                  └ models  :: Model data (eg: binary GLTF (GLB) files). 
                  └ shaders :: Shader programs.
```

By default the supported file extensions are mapped to a given asset folder
in `load\load.go`. 
```go
   var assetDirs = map[string]string{
       ".spv":  "assets/shaders", // spir-v compiled shader byte files
       ".shd":  "assets/shaders", // yaml shader configuration files.
       ".png":  "assets/images",  // png images, often textures.
       ".glb":  "assets/models",  // glb scenes, meshes, materials, animations, textures,...
       ".fnt":  "assets/fonts",   // glyph files exspect corresponding image.
       ".wav":  "assets/audio",   // sound data.
       ".yaml": "assets/data",    // data files
   }
```
These can be added to or changed using `load:SetAssetDir(ext, dir string)`

## Shaders <a name="shaders" />

Shaders are programs that run on the graphics card (GPU).
The GPU is separate from the CPU that the Go code runs on.
See the [Shaders](Shaders) section for more details.

Shader assets are comprised of program code for each pipeline stage. For example:
* `name.vert`  # Vertex shader code. A program that runs for each models vertex.
* `name.frag`  # Fragment shader code. A program that runs for each screen pixel.

Shader code must be compiled into SPIR-V byte code `*.spv` files using a
shader compile tool like `glslc`.
* `glslc name.vert -o name.vert.spv`
* `glslc name.frag -o name.frag.spv`

The Shader code must also be described by a yaml shader configuration file `name.shd`
which tells the engine about the shaders attributes, uniforms, and data types.
The names and order of the attributes and uniforms must match the shader code.
The configuration file is unique to the vu engine, eg: 
```yaml
# tex3D is a shader uses a texture for model color.
name: tex3D
pass: 3D
stages: [ vert, frag ]
attrs:
    - { name: position, data: vec3, scope: vertex }
    - { name: texcoord, data: vec2, scope: vertex }
uniforms:
    - { name: proj,  data: mat4,    scope: scene    }
    - { name: view,  data: mat4,    scope: scene    }
    - { name: color, data: sampler, scope: material }
    - { name: model, data: mat4,    scope: model    }
```

The supported shader attributes and uniforms can be seen in `vu/load/shd.go` and
can be modified or extended by updating the public data mapping files.

## Models <a name="models" />

Models are loaded from binary GLTF (GLB) files. These files contain
model vertex attributes like vertex position and vertex normal, as well
as model textures, materials, and animations.

### Materials <a name="materials" />

Vu supports GLTF and GLTF uses Physical Based Render (PBR) materials.
This means Vu models are rendered with PBR capable shaders.

### Animated Models <a name="animated" />

Animated models are vertex based models with additional animation data used
to alter the vertex positions over time. Animation data can be comprised of multiple
animations and it is the reponsibility of the code to play the right animation
in response to user input.

FUTURE: load GLTF animation information.

## Textures <a name="textures" />

Textures are 2D images: photos, or art. Textures are used either by themselves,
when displaying a picture in a 3D scene, or as wrappings, adding color to models
or other 3D surfaces.

The vu engine currently supports `.PNG` texture asset files.
See the [Textures](Textures) section for more details.

## Fonts <a name="fonts" />

Displaying [String](Strings) based text in 2D or 3D can be done with bitmapped fonts.
Part of what an engine does is take the text you want displayed and turn it into
a displayable image. This means taking a bitmapped image for each character in
a string and displaying them side by side. It does this using information from 2
different asset files:

* `source/font_name.fnt` : display information for each character in a font atlas.
* `images/font_name.png` : the font atlas with bit images of each character.

See the [Labels](Labels) section for more details.

## Audio <a name="images" />

Audio is played using [OpenAL](https://www.openal.org). This allows sounds to be
played in a virtual space with a position for the sound and a position for the
listener. Sounds closer to the listener, in the virtual space, will be louder.

The vu engine currently supports `.WAV` audio files.
See the [Audio](Audio) section for more details.
