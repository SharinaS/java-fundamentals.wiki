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



# Resources
## What is a Linked List
### From Code Fellows: What is a Linked List
https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-05/resources/singly_linked_list.html
### From Medium: What's a Linked List Anyway?
https://medium.com/basecs/whats-a-linked-list-anyway-part-1-d8b7e6508b9d
### Big O and Linked Lists, and how to Grow a Linked List
* Great article with algorithms and diagrams and pictures
https://medium.com/basecs/whats-a-linked-list-anyway-part-2-131d96f71996

# Examples

## Pseudocode from class
``` LinkedListNode current == head;
while(current !=null) {
S.o.pl(current.value);
current = current.next;
}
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