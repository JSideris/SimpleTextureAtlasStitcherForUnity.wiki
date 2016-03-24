This is a command line tool for stitching together textures to be used in texture swapping. The focus is on unity but other frameworks can benefit as well. The tool exports the stitched-together textures as out.png, and also exports a out.cs with code that defines each region of the file. Make sure the file names (minus their extensions) can qualify as valid C# variable names.

The texture files will all be stitched together in a row. I created this expecting that all textures would be the same size, however the program will accept texture files of different sizes but it doesn't currently attempt to pack them efficiently.

Please contribute.

Things to fix:
* Variable Name Checker / Fixer.

Things to add:
* Pack textures efficiently into a large square-oid for efficient storage and better UX.
* Option to add command line arguments to allow for custom behavior.
* Support sprite animations by grouping textures in a similar folder.
* Support for other frameworks other than unity.