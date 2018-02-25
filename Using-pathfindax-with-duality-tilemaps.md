This tutorial assumes you have some basic knowledge of how duality tilemaps work. If you do not then follow this tutorial first: https://github.com/AdamsLair/duality/wiki/Tilemaps

Before continuing ensure you have installed `Duality.Plugins.Pathfindax.Tilemaps.core` through the duality package manager.  

First create a ```Tilemap```. To make it more interesting be sure to add some collision too:
[[https://raw.githubusercontent.com/Barsonax/Pathfindax/master/Source/Code/Tutorials/Tilemaps/Step1.png]]

Then add a ```TilemapNodeGridGenerator``` and a ```AStarGridPathfinderComponent```.
[[https://raw.githubusercontent.com/Barsonax/Pathfindax/master/Source/Code/Tutorials/Tilemaps/Step2.png]]

The ```TilemapNodeGridGenerator``` will generate a nodegrid based upon the collisions in your tilemap. The ```AStarPathfinderComponent``` will use this nodegrid to do its pathfinding.

Now we have the basic scene setup we can move on to some coding. First thing you have to do when you open your project in visual studio is to add references to Pathfindax. You can do this by using nuget:
[[https://raw.githubusercontent.com/Barsonax/Pathfindax/master/Source/Code/Tutorials/Tilemaps/Step4.png]]

Alternatively you could do this manually by using addreference and browse to the dll's.

In your component add the following code now:
https://github.com/Barsonax/Pathfindax/blob/master/Source/Code/Duality.Plugins.Pathfindax.Examples/Components/PathFollowerComponent.cs

This will request a path when you click with the mouse button and when that path is solved it will start following it. The ```AgentSize``` property will determine the size of the agent so a ```AgentSize``` of 3 would mean the agent occupies 3 nodes and wont fit in a gap thats just 1 node big. Finally we have a ```CollisionCategory``` which will determine what our agent would collide with.
 
Now add your component to a new gameobject:
[[https://raw.githubusercontent.com/Barsonax/Pathfindax/master/Source/Code/Tutorials/Tilemaps/Step6.png]]

Also since its nice to actually see something and we need a position add a ```SpriteRenderer``` and a ```Transform``` to this gameobject. We still do not have a ```Camera``` in our scene so add this too and position it so you can see the tilemap:
[[https://raw.githubusercontent.com/Barsonax/Pathfindax/master/Source/Code/Tutorials/Tilemaps/Step7.png]]

Our component also needs a reference to the ```Camera``` component since it subscribes to the ButtonDown event of the ```Camera```.
[[https://raw.githubusercontent.com/Barsonax/Pathfindax/master/Source/Code/Tutorials/Tilemaps/Step8.png]]

Thats it now run the game and when you click somewhere it will start to move to that position.

A similar setup can also be found in the source here: https://github.com/Barsonax/Pathfindax/tree/master/Data/PathFollowerExample