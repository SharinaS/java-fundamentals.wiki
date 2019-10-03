# Resources:
### Notes from CodeFellows - nice diagrams
https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-15/resources/Trees.html

# Trees
## TreeNodes
A treenode has a value, a left and a right. 

## Traversals available when dealing with a tree:
1. Depth First has three ways to travels the HEIGHT of a tree. Each way has a pattern it travels:
### (1) Preorder - root, left, right
```
ALGORITHM PreOrder(node)
// INPUT <-- root Node
// OUTPUT <-- preorder output of tree nodes

    OUTPUT <-- node.Value

    if node.LeftChild is not Null
        PreOrder(node.LeftChild)

    if node.RightChild is not NULL
        PreOrder(node.RightChild)
```
Recursion Option:
```
preOrder Print(Node root) {
  print(root.value);
  if(left not null) preOrderPrint(root.left)
  if(right not null) preOrderPrint(root.right)
}
```
### (2) Inorder - left, root, right```ALGORITHM InOrder(node)
```
// INPUT <-- root node
// OUTPUT <-- inorder output of tree nodes

    if node.LeftChild is not NULL
        InOrder(node.LeftChild)

    OUTPUT <-- node.Value

    if node.RightChild is not null
        InOrder(node.RightChild)```
```
Recursion Option:
```
InOrder Print(Node root) {
  print(root.value);
  if(left not null) InOrderPrint(root.left)
  if(right not null) InOrderPrint(root.right)
}
```
### (3) Postorder - left, right, root
```
ALGORITHM PostOrder(node)
// INPUT <-- root node
// OUTPUT <-- postorder output of tree nodes

    if node.LeftChild is not NULL
        InOrder(node.LeftChild)

    if node.RightChild is not null
        InOrder(node.RightChild)

    OUTPUT <-- node.Value
```
Recursion Option:
```
PostOrder Print(Node root) {
  print(root.value);
  if(left not null) PostOrderPrint(root.left)
  if(right not null) PostOrderPrint(root.right)
}
```

2. Breadth First - Iterates through a tree by traveling through each level of the tree, node by node. 
* Uses a queue 
```
ALGORITHM BreadthFirst(root)
//INPUT <-- root node
// OUTPUT <-- front node of queue to console

    Queue breadth <-- new Queue()
	breadth.Enqueue(root)
		
	while breadth.Peek
	    Node front = breadth.Dequeue()
		OUTPUT <-- front.Value

		if front.LeftChild is not null
			breadth.Enqueue(front.LeftChild)

		if front.RightChild is not NULL
			breadth.Enqueue(front.RightChild)
```

## Binary Trees
Only contain at most 2 children. No particular sorting order exists for binary trees. Add nodes where ever there's space.

## Binary Search Trees
All values smaller than the root are placed to the left, and all values greater than the root are placed to the right. Note that this is different than a binary tree.