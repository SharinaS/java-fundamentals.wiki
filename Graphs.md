
## Definitions
* Nodes - aka vertices
* Vertex - A vertex, also called a “node”, is a data object that can have zero or more adjacent vertices.
* Edge - An edge is a connection between two nodes (like the edge of a cube)
* Neighbor - The neighbors of a node are its adjacent nodes, i.e., are connected via an edge.
* Degree - The degree of a vertex is the number of edges connected to that vertex.
* Undirected Graph - each edge is undirected or bi-directional (Facebook or LinkedIn)
* Directed Graph - every edge is directed (Twitter or Instagram) and is usually represented with arrows for edges.

## Types of graphs
* completed, connected, and disconnected
* acyclic and cyclic
* weighted

## Graph representations
* Adjacency Matrix
* Adjacency List

## Traverse through a graph
* Breadth First
```
public List<Node> BreadthFirst(Node root)
{
    List<Node> order = new List<Node>();
    Queue<Node> breadth = new Queue<Node>();
    breadth.Enqueue(root);

    while (breadth.TryPeek(out root))
    {
        Node front = breadth.Dequeue();
        order.Add(front);

        foreach (Node child in front.Children)
        {
            if(!child.Visited)
            {
                child.Visited = true;
                breadth.Enqueue(child);
            }
        }
    }

    return order;
}
```
* Depth first

# Resources
### Code Fellows Guide on Graphs
https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/graphs.html

### Code Fellows lecture from Code401-Java-d6
https://github.com/codefellows/seattle-java-401d6/tree/master/class-35
