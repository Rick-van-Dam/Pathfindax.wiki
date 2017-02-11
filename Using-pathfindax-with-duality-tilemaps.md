This tutorial assumes you know how duality tilemaps work. If you do not know this then follow this tutorial first: https://github.com/AdamsLair/duality/wiki/Tilemaps

First create a tilemap. Be sure to add some collision here:
[[https://raw.githubusercontent.com/Barsonax/Pathfindax/develop/Source/Code/Tutorials/Tilemaps/Step1.png]]

Then add a TilemapNodeGridGenerator and a AStarPathfinderComponent.
[[https://raw.githubusercontent.com/Barsonax/Pathfindax/develop/Source/Code/Tutorials/Tilemaps/Step2.png]]

The TilemapNodeGridGenerator will generate a nodegrid based upon the collisions in your tilemap. The AStarPathfinderComponent will use this nodegrid to do its pathfinding. Note that if you want to use agents with different sizes then you have to fill in the MaxCalculatedClearance in the TilemapNodeGridGenerator:
[[https://raw.githubusercontent.com/Barsonax/Pathfindax/develop/Source/Code/Tutorials/Tilemaps/Step3.png]]

Now we have the basic scene setup we can move on to some coding. First thing you have to do when you open your project in visual studio is to add references to Pathfindax. You can do this by using nuget:
[[https://raw.githubusercontent.com/Barsonax/Pathfindax/develop/Source/Code/Tutorials/Tilemaps/Step4.png]]

Alternatively you could do this manually by using addreference and browse to the dll's.

In your component add the following code now:
[[https://raw.githubusercontent.com/Barsonax/Pathfindax/develop/Source/Code/Tutorials/Tilemaps/Step5.png]]
'''cs
using System.Linq;
using Duality.Components;
using Duality.Components.Renderers;
using Duality.Input;
using Duality.Plugins.Pathfindax.PathfindEngine;
using Pathfindax.Nodes;
using Pathfindax.PathfindEngine;
using Pathfindax.Primitives;

namespace Duality.Plugins.Pathfindax.Examples.Components
{
	public class PathFollowerComponent : Component, ICmpUpdatable, ICmpInitializable
	{
		public int TimeBetweenMovements { get; set; }
		public byte AgentSize { get; set; }
		public PathfindaxCollisionCategory CollisionCategory { get; set; }
		private Transform _transform;
		private SpriteRenderer _spriteRenderer;
		private Vector2[] _path;
		private int _pathIndex;
		private PathfinderProxy _pathfinderProxy;
		public Camera Camera { get; set; }

		private int counter;
		public void OnUpdate()
		{
			counter++;
			if (counter > TimeBetweenMovements)
			{
				counter = 0;
				if (_path != null)
				{
					Vector2 target;
					if (_pathIndex < _path.Length)
					{
						target = _path[_pathIndex];
					}
					else
					{
						_pathIndex = 0;
						_path = null;
						return;
					}

					_transform.MoveToAbs(target);
					if (MathF.Distance(_transform.Pos.X, _transform.Pos.Y, target.X, target.Y) < 0.1f)
					{
						_pathIndex++;
					}
				}
			}
		}

		public void OnInit(InitContext context)
		{
			if (context == InitContext.Activate && DualityApp.ExecContext == DualityApp.ExecutionContext.Game)
			{
				_transform = GameObj.GetComponent<Transform>();
				_spriteRenderer = GameObj.GetComponent<SpriteRenderer>();
				DualityApp.Mouse.ButtonDown += Mouse_ButtonDown;
				_pathfinderProxy = new PathfinderProxy();
			}
		}

		private void Mouse_ButtonDown(object sender, MouseButtonEventArgs e)
		{
			var targetPos = Camera.GetSpaceCoord(e.Position);
			var request = new PathRequest(OnRequestCompleted, new PositionF(_transform.Pos.X, _transform.Pos.Y), new PositionF(targetPos.X, targetPos.Y), AgentSize, CollisionCategory);
			_pathfinderProxy.RequestPath(request);
		}

		private void OnRequestCompleted(CompletedPath completedPath)
		{
			if (completedPath.Path != null)
				_path = completedPath.Path.Select(pos => new Vector2(pos.X, pos.Y)).ToArray();
		}

		public void OnShutdown(ShutdownContext context)
		{
			DualityApp.Mouse.ButtonDown -= Mouse_ButtonDown;
		}
	}
}

'''

This will request a path when you click with the mouse button and when that path is solved it will start following it. The TimeBetweenMovements property can be used to slow down the movement so you can better see where it moves. The AgentSize property can be used to calculate a path for a agent that is bigger than 1 node. So a AgentSize of 3 would mean the agent occupies 3 nodes and wont fit in a gap of 1 node.

Now add your component to a new gameobject:
[[https://raw.githubusercontent.com/Barsonax/Pathfindax/develop/Source/Code/Tutorials/Tilemaps/Step6.png]]

Also since its nice to actually see something and we need a position add a spriterenderer and a transform to this gameobject. We still do not have a camera in our scene so add this too and position it so you can see the tilemap:
[[https://raw.githubusercontent.com/Barsonax/Pathfindax/develop/Source/Code/Tutorials/Tilemaps/Step7.png]]

Our component also needs a camera to figure out where the mouse button was clicked so drag this camera to this property:
[[https://raw.githubusercontent.com/Barsonax/Pathfindax/develop/Source/Code/Tutorials/Tilemaps/Step8.png]]

Thats it now run the game and when you click somewhere it will start to move to that position.

A similar setup can also be found in the source here: https://github.com/Barsonax/Pathfindax/tree/develop/Data/PathFollowerExample