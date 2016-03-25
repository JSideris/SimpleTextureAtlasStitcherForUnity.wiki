## Description

This is a command line tool for stitching together textures to be used in texture swapping. The focus is on unity but other frameworks can benefit as well. The tool exports the stitched-together textures as out.png, and also exports a out.cs with code that defines each region of the file. Make sure the file names (minus their extensions) can qualify as valid C# variable names.

The texture files will all be stitched together in a row. I created this expecting that all textures would be the same size, however the program will accept texture files of different sizes but it doesn't currently attempt to pack them efficiently.

## Sample Output 

C# output will be saved to out.cs. The following sample output corresponds to a folder containing many texture files:

_Note that the file names are in the format Water01.png, etc. The program does not currently add numeric suffixes._

```c#
public class TextureRegion
{
	public int x;
	public int y;
	public int width;
	public int height;
	public float u1 { get { return (float)x / TextureAtlas.totalWidth; } }
	public float u2 { get { return (float)(x + width) / TextureAtlas.totalWidth; } }
	public float v1 { get { return (float)y / TextureAtlas.totalHeight; } }
	public float v2 { get { return (float)(y + height) / TextureAtlas.totalHeight; } }

}

public static class TextureAtlas
{

	public static TextureRegion Earth01 = new TextureRegion { x = 0, y = 0, width = 128, height = 128 };
	public static TextureRegion Earth02 = new TextureRegion { x = 128, y = 0, width = 128, height = 128 };
	public static TextureRegion Earth03 = new TextureRegion { x = 256, y = 0, width = 128, height = 128 };
	public static TextureRegion Earth04 = new TextureRegion { x = 384, y = 0, width = 128, height = 128 };
	public static TextureRegion Grass01 = new TextureRegion { x = 512, y = 0, width = 128, height = 128 };
	public static TextureRegion Grass02 = new TextureRegion { x = 640, y = 0, width = 128, height = 128 };
	public static TextureRegion Grass03 = new TextureRegion { x = 768, y = 0, width = 128, height = 128 };
	public static TextureRegion Grass04 = new TextureRegion { x = 896, y = 0, width = 128, height = 128 };
	public static TextureRegion Ice01 = new TextureRegion { x = 1024, y = 0, width = 128, height = 128 };
	public static TextureRegion Ice02 = new TextureRegion { x = 1152, y = 0, width = 128, height = 128 };
	public static TextureRegion Ice03 = new TextureRegion { x = 1280, y = 0, width = 128, height = 128 };
	public static TextureRegion Ice04 = new TextureRegion { x = 1408, y = 0, width = 128, height = 128 };
	public static TextureRegion Lava01 = new TextureRegion { x = 1536, y = 0, width = 128, height = 128 };
	public static TextureRegion Lava02 = new TextureRegion { x = 1664, y = 0, width = 128, height = 128 };
	public static TextureRegion Lava03 = new TextureRegion { x = 1792, y = 0, width = 128, height = 128 };
	public static TextureRegion Lava04 = new TextureRegion { x = 1920, y = 0, width = 128, height = 128 };
	public static TextureRegion Rock01 = new TextureRegion { x = 2048, y = 0, width = 128, height = 128 };
	public static TextureRegion Rock02 = new TextureRegion { x = 2176, y = 0, width = 128, height = 128 };
	public static TextureRegion Rock03 = new TextureRegion { x = 2304, y = 0, width = 128, height = 128 };
	public static TextureRegion Rock04 = new TextureRegion { x = 2432, y = 0, width = 128, height = 128 };
	public static TextureRegion Sand01 = new TextureRegion { x = 2560, y = 0, width = 128, height = 128 };
	public static TextureRegion Sand02 = new TextureRegion { x = 2688, y = 0, width = 128, height = 128 };
	public static TextureRegion Sand03 = new TextureRegion { x = 2816, y = 0, width = 128, height = 128 };
	public static TextureRegion Sand04 = new TextureRegion { x = 2944, y = 0, width = 128, height = 128 };
	public static TextureRegion Water01 = new TextureRegion { x = 3072, y = 0, width = 128, height = 128 };
	public static TextureRegion Water02 = new TextureRegion { x = 3200, y = 0, width = 128, height = 128 };
	public static TextureRegion Water03 = new TextureRegion { x = 3328, y = 0, width = 128, height = 128 };
	public static TextureRegion Water04 = new TextureRegion { x = 3456, y = 0, width = 128, height = 128 };

	public static int totalWidth = 3584;
	public static int totalHeight = 128;
}
```

## Applying the Right Texture

You'll need to apply the appropriate UV coordinates to your mesh. Here's an example from a project I worked on that drew the texture onto a hexagonal column. The height of the column is large, so the pattern repeats along the V direction.

```c#
Mesh mesh;
float sin60 = Mathf.Sin(Mathf.PI / 3);
float sin30 = Mathf.Sin(Mathf.PI / 6);
float radius = 0.5f;
float depth = 10f;

//Create the Hexagonal Column:
private void Generate()
{
	GetComponent<MeshFilter>().mesh = mesh = new Mesh();
	mesh.name = "Hexagon";
	vertices = new Vector3[18];

	//Need two sets of identical verticies on the top hexagon. One for the surface UVs and one for the side UVs.
	vertices[0] = vertices[6] = new Vector3(-radius, 0, 0);
	vertices[1] = vertices[7] = new Vector3(-radius * sin30, 0, radius * sin60);
	vertices[2] = vertices[8] = new Vector3(radius * sin30, 0, radius * sin60);
	vertices[3] = vertices[9] = new Vector3(radius, 0, 0);
	vertices[4] = vertices[10] = new Vector3(radius * sin30, 0, -radius * sin60);
	vertices[5] = vertices[11] = new Vector3(-radius * sin30, 0, -radius * sin60);

	vertices[12] = new Vector3(-radius, -depth, 0);
	vertices[13] = new Vector3(-radius * sin30, -depth, radius * sin60);
	vertices[14] = new Vector3(radius * sin30, -depth, radius * sin60);
	vertices[15] = new Vector3(radius, -depth, 0);
	vertices[16] = new Vector3(radius * sin30, -depth, -radius * sin60);
	vertices[17] = new Vector3(-radius * sin30, -depth, -radius * sin60);


	Vector4[] tangents = new Vector4[vertices.Length];
	Vector4 tangent = new Vector4(1f, 0f, 0f, -1f);
	for (var i = 0; i < tangents.Length; i++)
		tangents[i] = tangent;

	mesh.vertices = vertices;
	mesh.tangents = tangents;

	int[] triangles = new int[16 * 3];

	//First the 4 surface triangles.
	triangles[0] = 0;
	triangles[1] = 1;
	triangles[2] = 5;

	triangles[3] = 2;
	triangles[4] = 3;
	triangles[5] = 4;

	triangles[6] = 1;
	triangles[7] = 2;
	triangles[8] = 4;

	triangles[9] = 1;
	triangles[10] = 4;
	triangles[11] = 5;

	//Walls of the column (6 * 2 triangles).
	for (var i = 0; i < 6; i++)
	{
		triangles[12 + i * 6 + 0] = 6 + (i + 1) % 6;
		triangles[12 + i * 6 + 1] = 6 + i + 0;
		triangles[12 + i * 6 + 2] = 6 + i + 6;

		triangles[12 + i * 6 + 3] = 6 + (i + 1) % 6;
		triangles[12 + i * 6 + 4] = 6 + i + 6;
		triangles[12 + i * 6 + 5] = 6 + ((i + 1) % 6) + 6;
	}

	mesh.triangles = triangles;
	mesh.RecalculateNormals();

	//This can be changed to any texture in the atlas, and even called efficiently during an update function.
	//More efficient than redrawing a new material.
	updateTexture(TextureAtlas.Rock01); 
}


//Texture Swapping:
public void updateTexture(TextureRegion region)
{	
	Vector2[] uvs = new Vector2[18];

	uvs[0] = new Vector2(region.u1, 0f);
	uvs[1] = new Vector2(region.u1 + (region.u2 - region.u1) * radius * (-sin30 + 1), radius * sin60);
	uvs[2] = new Vector2(region.u1 + (region.u2 - region.u1) * radius * (sin30 + 1), radius * sin60);
	uvs[3] = new Vector2(region.u2, 0f);
	uvs[4] = new Vector2(region.u1 + (region.u2 - region.u1) * radius * (sin30 + 1), -radius * sin60);
	uvs[5] = new Vector2(region.u1 + (region.u2 - region.u1) * radius * (-sin30 + 1), -radius * sin60);

	uvs[6] = new Vector2(region.u1, 0);
	uvs[7] = new Vector2(region.u2, 0);
	uvs[8] = new Vector2(region.u1, 0);
	uvs[9] = new Vector2(region.u2, 0);
	uvs[10] = new Vector2(region.u1, 0);
	uvs[11] = new Vector2(region.u2, 0);

	uvs[12] = new Vector2(region.u1, depth);
	uvs[13] = new Vector2(region.u2, depth);
	uvs[14] = new Vector2(region.u1, depth);
	uvs[15] = new Vector2(region.u2, depth);
	uvs[16] = new Vector2(region.u1, depth);
	uvs[17] = new Vector2(region.u2, depth);

	mesh.uv = uvs;
}
```

![](http://s12.postimg.org/qtweyqk9p/view.png)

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
