First create a tilemap:
[[https://raw.githubusercontent.com/Barsonax/Pathfindax/develop/Source/Code/Tutorials/Tilemaps/Step1.png]]




Pathfindax has built in support for duality and the tilemap plugin. The AStarPathfinderComponent can be used to enable pathfinding in your game. The easiest way to currently supply a nodegrid is to use the tilemaps. Simply drop a TilemapNodeGridGenerator component on a gameobject and it will search for any tilemaps in its children and generate a nodegrid for you. You can then drop a AStarPathfinderComponent on that same gameobject and it will get the nodegrid from the TilemapNodeGridGenerator. The pathfinder will now work and you can request paths from it. Do note that you have to wait till after the 2th frame before you can request a path.

If you are not using the tilemap plugin you currently have to create the nodegrid yourself.

The pathfinder is not accessed directly but by using the RequestPath method of the PathfinderProxy class. If you are only using 1 pathfinder in your scene then you won't need to provide a id as it will find it automatically.

Since finding the path is asynchronously (and multi threaded) so it wont block your game callbacks are used to supply you with the CompletedPath. If no path was found the Path variable will be null.