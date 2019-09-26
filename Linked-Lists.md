# Details about the Linked List
### The head
Does not have a value

### The end of the list
... is null. Null does not have a value. 

### The linked list's node's value:
The node roughly points to where in memory the information exists

### Nodes have two instance variables
1. One is the piece of data
2. and the other is the next linked node.

### Note about Java Objects:
Each object in Java has its instance variables. 
when you have a primitive it doesn't point to somewhere else. It stores the information there. That's why primitives don't have the value of null. B/C primitives aren't pointers, they can't be null, just zero or false. Null is literally a memory location which doesn't exist (it's something like zero). Note that null works differently in different languages. 

## Adding to a list
We add to the beginning. 
In Java, a linkedlist somehow wraps wraps around the nodes of the linked list.
Every time we create a list instance, it has a head variable, that points somewhere. When nothing else is created, that head points to null. The length of that list is therefore zero. There is the list instance that exists, however. When we add a value to a list, we need a node to store it in. That's when we create our very first node to be part of the list. We reassign the head to point to the node, and now the length of the list is now one. We always have one list that keeps track of that initial piece of data. Remember that first thing is the signpost, or container. 
Create a new node, which has the value of the new data. It's next is the old head. 
Set that new node to be the head.

# Arrays Versus Linked Lists
* Note: Arrays are stored all together in one location in memory
* Note: Linked lists are great for adding or remove values. 

## Arrays
* Get to a value at an index: O(1) <--- constant time
* Add a value: O(n) <---- terrible idea
* Iterating through: O(n)

## Linked lists
* Get to a value at an index: O(n) 
* Add a value: O(1) <--- specifically adding something to the beginning of the list. If at end, very slow.
* Iterating through: O(n)

# Resources
## Code from Code401 Linked List code examples, from Michelle Ferreirae
https://github.com/codefellows/seattle-java-401d6/blob/master/class-09/demo/LinkedList.java

## What is a Linked List
### From Code Fellows: What is a Linked List
https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-05/resources/singly_linked_list.html

### From Medium: What's a Linked List Anyway?
https://medium.com/basecs/whats-a-linked-list-anyway-part-1-d8b7e6508b9d

### Big O and Linked Lists, and how to Grow a Linked List
* Great article with algorithms and diagrams and pictures
https://medium.com/basecs/whats-a-linked-list-anyway-part-2-131d96f71996

# Examples

## Pseudocode from class to move through a list
``` LinkedListNode current == head;
while(current !=null) {
S.o.pl(current.value);
current = current.next;
}
```

## Method in Pseudocode to Count up the Number of Nodes
The linked list is the container, which holds the nodes. The length is the number of nodes.
```
int getLength(LinkedList list)
  LinkedListNode current = list.head
  in counter = 0

  while(current !=null)
    counter +=1
    current = current.next
  return counter
```

## An Example built by Jon Veach
```
LinkedList<String> names = new LinkedList<>();
names.add("Jon");
names.add("Bob");
names.addLast("Last"); //Adds to the end of the linkedlist
names.add("Tom");
names.add("Billy");
names.addFirst("First"); //Adds to the beginning of the linkedlist
names.remove(1); //Removed based on index position
System.out.println("Linked List " +names);
```



