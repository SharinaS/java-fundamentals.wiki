Goals for heaps:
1. Insert data
2. Get Maximum of all added data (or remove max)

Heaps are the data structure that underly a Priority queues. So, essentially, a priority queue is a heap with a fancy name.

To insert data, and get the max of the data inserted, trees turn out to be pretty useful. Heaps are a fancy tree at their heart. Their root node is the maximum value; that's what makes them a heap.

Heaps help when you are designing a class to do something. They come up at system design level questions. Heaps are interesting because they maintain a structure of rules regardless of whether something is removed or added to the heap. 

A heap is a tree where each node's value is greater than both children, and complete
```
          18
         /  \
        12   6
       / \   / \
      10  9  3  1
     /
    7    
           
```
Not a heap:
```
          18
         /  \
        12   6
       / \   / \
      10  9  3  1
           \
           7
```

To get max of all data, check the root of the tree - 0(1) time!

To add data:
1. add the new node at the correct spot
2. Probably that spot is not where the value belongs, so bubble the value up the tree until the correct spot is found. 
* compare it to its parent - bubble it if needed (swap the two values). 
* Compare it to its parent - bubble it if needed
* Worse case scenario is replacing the max, so worse case is the height of the tree. Heaps are a balanced tree, so you can't have it deeper than O(h) --> so it takes a time of O(lg(n)).

To remove the root (or the max value):
1. We need the bottom row, farthest right node to be removed first, to replace the temporary root node. 
2. Do the swap with the new root's child, whichever is bigger. 
3. Continue bubbling down until the node is in the appropriate spot compared to its children. 

To represent a heap, you can use an array, without using index 0 (cross it out) as a breadth-first traversal. 
* For a node at index `i`, its left child is at `2*i`, and its right child is at `2*i+1`

```
       8
      / \
     2   6
    /
   1
```
Array will be: [X,8,2,6,1]

add 5: 
Array will be: [X,8,2,6,1,5] --> [X,8,5,6,1,2]
```
       8
      / \
     2   6
    / \
   1   5
```
... which turns into (after bubbling):
```
       8
      / \
     5   6
    / \
   1   2
```


Heapify:
This is when we look at the value and its children, and bubble the value down until we find it's proper place in the tree. 

# Resources
* [Front Row for Java d9 on Feb 4, 2020 from 4pm-5ish pm](https://frontrowviews.com/Home/Event/Play/5e387fdc5d3b3c13581aff93)
* [Demo code from Michelle F from Java Code-d9 on Feb 4, 2020](https://github.com/codefellows/seattle-java-401d9/tree/master/class-20). Includes two versions - one based on arrays and the other based on nodes (with secret paths).