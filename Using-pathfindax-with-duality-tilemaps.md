This tutorial assumes you have some basic knowledge of how duality tilemaps work. If you do not then follow this tutorial first: https://github.com/AdamsLair/duality/wiki/Tilemaps

Before continuing ensure you have installed `Duality.Plugins.Pathfindax.Tilemaps.core` through the duality package manager.  

First create a tilemap. To make it more interesting be sure to add some collision too:
[[https://raw.githubusercontent.com/Barsonax/Pathfindax/master/Source/Code/Tutorials/Tilemaps/Step1.png]]

Then add a ```TilemapNodeGridGenerator``` and a ```AStarGridPathfinderComponent```.
[[https://raw.githubusercontent.com/Barsonax/Pathfindax/master/Source/Code/Tutorials/Tilemaps/Step2.png]]

The ```TilemapNodeGridGenerator``` will generate a nodegrid based upon the collisions in your tilemap. The ```AStarPathfinderComponent``` will use this nodegrid to do its pathfinding. Note that if you want to use agents with different sizes then you have to fill in the MaxCalculatedClearance in the TilemapNodeGridGenerator:
[[https://raw.githubusercontent.com/Barsonax/Pathfindax/master/Source/Code/Tutorials/Tilemaps/Step3.png]]

Now we have the basic scene setup we can move on to some coding. First thing you have to do when you open your project in visual studio is to add references to Pathfindax. You can do this by using nuget:
[[https://raw.githubusercontent.com/Barsonax/Pathfindax/master/Source/Code/Tutorials/Tilemaps/Step4.png]]

Alternatively you could do this manually by using addreference and browse to the dll's.

In your component add the following code now:
https://github.com/Barsonax/Pathfindax/blob/master/Source/Code/Duality.Plugins.Pathfindax.Examples/Components/PathFollowerComponent.cs

This will request a path when you click with the mouse button and when that path is solved it will start following it. The TimeBetweenMovements property can be used to slow down the movement so you can better see where it moves. The AgentSize property can be used to calculate a path for a agent that is bigger than 1 node. So a AgentSize of 3 would mean the agent occupies 3 nodes and wont fit in a gap of 1 node. Finally we have a CollisionCategory which will determine what our agent would collide with. Note that this implementation supports both grid and nongrid maps.
 
Now add your component to a new gameobject:
[[https://raw.githubusercontent.com/Barsonax/Pathfindax/master/Source/Code/Tutorials/Tilemaps/Step6.png]]

Also since its nice to actually see something and we need a position add a ```SpriteRenderer``` and a ```Transform``` to this gameobject. We still do not have a ```Camera``` in our scene so add this too and position it so you can see the tilemap:
[[https://raw.githubusercontent.com/Barsonax/Pathfindax/master/Source/Code/Tutorials/Tilemaps/Step7.png]]

Our component also needs a camera to figure out where the mouse button was clicked so drag this camera to this property:
[[https://raw.githubusercontent.com/Barsonax/Pathfindax/master/Source/Code/Tutorials/Tilemaps/Step8.png]]

Thats it now run the game and when you click somewhere it will start to move to that position.

A similar setup can also be found in the source here: https://github.com/Barsonax/Pathfindax/tree/master/Data/PathFollowerExample