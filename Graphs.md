## Examples of graphs in real life
* social networks - nodes are people, edges are friendship

## Weights
Create an Edge class to handle weights

Edge<T>
* int weight; 
*  Node<T> node 

Node<T> 
* T value 
* List<Edge<T>> neighbors

Graph<T>
* Set<Node<T>;
* nodes;

If you have a Person, Alice, who is connected to Bob:
* Alice --> Edge of 0.8 --> Bob --> Edge of 0.8 --> Alice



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
### Breadth First Traverse
Has a Queue!

Must keep track of the nodes visited. Use a Set and a Queue. As we visit nodes in the queue, we simultaneiously add those nodes to the Set. 

Before taking anything out of the tree, you must add it to the queue and the set. If thing is in the set, leave it alone. Otherwise, repeat by adding the thing to the queue and to the set.

This is a tool, that allows you to write a search for the max, insertion, or anything that requires traversing. Consider writing the travrsal as a toString method so it's easier to test. 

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
### Depth first
Has a Stack!
```
depth-first traverse (Node start)
  // Create a hashset of nodes thus far seen
  HashSet<Node> seen = new Hashset<>();
  // stack to add nodes to
  Stack <Node> toVisit = newSTack<>();
  
  toVisit.add(start);

  // as long as we have stuff to visit, we do work
  * while(! toVisit.empty()) {
    // grab the top of the node off the stack
    Node current = toVisit.peek();
   seen.add(current
   // check if it has neighbors to visit
   for( Node neighbor : current.neighbor() {
      if( !seen.contains(neighbor)) {
         toVisit.push(neighbor);
         continue(*)
       }
   }
   toVisit.pop();
    
```

For code solution to find depth-first pre-order traversal order of a graph, see this [interesting page with code](http://myitlearnings.com/depth-first-search-dfs-for-traversing-a-graph/). 

# Adjacency List
Note that an adjacency matrix is the theory behind it.

Containing data structure, then a node that goes inside it, just like for linkedlist, quueue and trees.

Graph will have a set of nodes `Set<Nodes>`. Each of our Nodes has a T value, and a List<Node> as neighbors. 
```
Graph
  Set<Nodes>

Node <T value>
List<Node> neighbors
```

For graph of dragons shown in class example (fire, lightening, etc):
* There are six nodes - fire, lightening, water, earth, love, spirit
  * Fire node's neighbors is water
  * Lightening neighbors everything excpet for spriit
  * water's neighbor is fire
  * spirit and love have no neighbors
  * earth has lightening and love as neighbors

Note that in graphs, the fact that there are nodes and edges means we care very much about which nodes each node is connected to. The person using the graph interacts with the nodes. This is very different from linkedLists, where the user doesn't interact with the node. 



# Resources
### Code Fellows Guide on Graphs
https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-35/resources/graphs.html

### Code Fellows lecture from Code401-Java-d6
https://github.com/codefellows/seattle-java-401d6/tree/master/class-35

### Step through of Depth-First Traverse on FrontRow
[Nov 1 at and around 4pm](https://frontrowviews.com/Home/Event/Play/5d76a96fbdb9b10d0cb5ce2c)

### Code Challenges written by Sharina
[Code challenges](https://github.com/SharinaS/data-structures-and-algorithms/tree/master/code401Challenges/src/main/java/code401Challenges/graph), including implementation of Graph data structure.

### Back to Back SWE Youtube Tutorial
[Depth First & Breadth First Graph Search - DFS & BFS Graph Searching Algorithms](https://www.youtube.com/watch?v=TIbUeeksXcI)
