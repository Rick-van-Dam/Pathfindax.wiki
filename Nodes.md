A normal game world is not directly suited for pathfinding. In order to use algorithms like A* we have to simplify the gameworld. We do this by making a representation of the game world with nodes. Each node has a position and zero or more connections to other nodes. The interface looks like this:


`	public interface INode<T> : INode
		where T : INode
	{
		/// <summary>
		/// The connections to other nodes.
		/// </summary>
		IList<T> Connections { get; set; }
	}`

`	public interface INode
	{
		/// <summary>
		/// Is this node traversable or not?
		/// </summary>
		bool Walkable { get; set; }

		/// <summary>
		/// The local world position in the grid.
		/// </summary>
		PositionF Position { get; }
	}`
