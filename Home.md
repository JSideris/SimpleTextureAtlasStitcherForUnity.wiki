## Description

This is a command line tool for stitching together textures to be used in texture swapping. The focus is on unity but other frameworks can benefit as well. The tool exports the stitched-together textures as out.png, and also exports a out.cs with code that defines each region of the file. Make sure the file names (minus their extensions) can qualify as valid C# variable names.

The texture files will all be stitched together in a row. I created this expecting that all textures would be the same size, however the program will accept texture files of different sizes but it doesn't currently attempt to pack them efficiently.

## Sample Output 

C# output will be saved to out.cs. The following sample output corresponds to a folder containing many texture files:

_Note that the file names are in the format Water01.png, etc. The program does not currently add numeric suffixes._

```c#
public class TextureRegion
{
	public string name;
	public int x;
	public int y;
	public int width;
	public int height;
}

public static class TextureAtlas
{
	public static TextureRegion Earth01 = new TextureRegion{name = "Earth01", x = 0, y = 0, width = 128, height = 128};
	public static TextureRegion Earth02 = new TextureRegion{name = "Earth02", x = 128, y = 0, width = 128, height = 128};
	public static TextureRegion Earth03 = new TextureRegion{name = "Earth03", x = 256, y = 0, width = 128, height = 128};
	public static TextureRegion Earth04 = new TextureRegion{name = "Earth04", x = 384, y = 0, width = 128, height = 128};
	public static TextureRegion Grass01 = new TextureRegion{name = "Grass01", x = 512, y = 0, width = 128, height = 128};
	public static TextureRegion Grass02 = new TextureRegion{name = "Grass02", x = 640, y = 0, width = 128, height = 128};
	public static TextureRegion Grass03 = new TextureRegion{name = "Grass03", x = 768, y = 0, width = 128, height = 128};
	public static TextureRegion Grass04 = new TextureRegion{name = "Grass04", x = 896, y = 0, width = 128, height = 128};
	public static TextureRegion Ice01 = new TextureRegion{name = "Ice01", x = 1024, y = 0, width = 128, height = 128};
	public static TextureRegion Ice02 = new TextureRegion{name = "Ice02", x = 1152, y = 0, width = 128, height = 128};
	public static TextureRegion Ice03 = new TextureRegion{name = "Ice03", x = 1280, y = 0, width = 128, height = 128};
	public static TextureRegion Ice04 = new TextureRegion{name = "Ice04", x = 1408, y = 0, width = 128, height = 128};
	public static TextureRegion Lava01 = new TextureRegion{name = "Lava01", x = 1536, y = 0, width = 128, height = 128};
	public static TextureRegion Lava02 = new TextureRegion{name = "Lava02", x = 1664, y = 0, width = 128, height = 128};
	public static TextureRegion Lava03 = new TextureRegion{name = "Lava03", x = 1792, y = 0, width = 128, height = 128};
	public static TextureRegion Lava04 = new TextureRegion{name = "Lava04", x = 1920, y = 0, width = 128, height = 128};
	public static TextureRegion Rock01 = new TextureRegion{name = "Rock01", x = 2048, y = 0, width = 128, height = 128};
	public static TextureRegion Rock02 = new TextureRegion{name = "Rock02", x = 2176, y = 0, width = 128, height = 128};
	public static TextureRegion Rock03 = new TextureRegion{name = "Rock03", x = 2304, y = 0, width = 128, height = 128};
	public static TextureRegion Rock04 = new TextureRegion{name = "Rock04", x = 2432, y = 0, width = 128, height = 128};
	public static TextureRegion Sand01 = new TextureRegion{name = "Sand01", x = 2560, y = 0, width = 128, height = 128};
	public static TextureRegion Sand02 = new TextureRegion{name = "Sand02", x = 2688, y = 0, width = 128, height = 128};
	public static TextureRegion Sand03 = new TextureRegion{name = "Sand03", x = 2816, y = 0, width = 128, height = 128};
	public static TextureRegion Sand04 = new TextureRegion{name = "Sand04", x = 2944, y = 0, width = 128, height = 128};
	public static TextureRegion Water01 = new TextureRegion{name = "Water01", x = 3072, y = 0, width = 128, height = 128};
	public static TextureRegion Water02 = new TextureRegion{name = "Water02", x = 3200, y = 0, width = 128, height = 128};
	public static TextureRegion Water03 = new TextureRegion{name = "Water03", x = 3328, y = 0, width = 128, height = 128};
	public static TextureRegion Water04 = new TextureRegion{name = "Water04", x = 3456, y = 0, width = 128, height = 128};
}
```

## Applying the Right Texture

You'll need to apply the appropriate UV coordinates to your mesh.

## Tiling the Textures

This is a tricky subject. I'm not an expert in Unity and as far as I know there is no built-in way to allow the textures to be tiled. There may be some options in the asset store. Still, there are a couple options that have worked for me.

* Stretch the textures.
* Tile the textures along the V direction (but not the U direction).
* Break your mesh into many small parts (typically squares) and set the UV settings for each section accordingly.

## Contribute

Things to fix:
* Variable Name Checker / Fixer.

Things to add:
* Option to add command line arguments to allow for custom behavior.
* Support sprite animations by grouping textures in a similar folder.
* Create helper functions or shaders to tile the atlased texture onto a mesh.
* Pack textures efficiently into a large square-oid for efficient storage and better UX.
* Support for normal maps, height maps, masks, and more.
* Support for other frameworks other than unity.
