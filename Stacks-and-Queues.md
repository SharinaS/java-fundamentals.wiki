Choose the appropriate data structure for what you're doing

# Resources
### Stacks and Queues text and drawings:
https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-10/resources/stacks_and_queues.html

### Code Fellows class notes:
https://github.com/codefellows/seattle-java-401d6/tree/master/class-10

### Oracle docs will show established methods:
Stack --> https://docs.oracle.com/javase/7/docs/api/java/util/Stack.html

Queue --> https://docs.oracle.com/javase/7/docs/api/java/util/Queue.html


# Stacks 
LIFO

### Examples
* Stack is the browser history
* Up arrow key in command line works as a stack

### Methods
* push()
* pop()
* peek - return the value of the top without changing the value of that top
* toString()
* isEmpty()

```
Stack s = new Stack();
s.push(4);    <----------- stack now looks like: 73
s.push(73);                                      4
sopl(s.peek())                                   
sopl(s.pop());
sopl(s.pop());
sopl(s.pop()); <------------ this hopefully throws an exception
```

Stacks look identical to linked lists when drawing them out and visualizing what they do.

### private versus public
* Instance variables should be private
* Methods are public 

# Queues
FIFO

### Examples
* Print queue on the printer 

### Methods
* enqueue
* dequeue
* Peek
* toString()
* isEmpty() - check if the front is null 

private versus public 
* Instance variables should be private
* Methods are public 

### About
Pointers go from front to back. This means we can remove nodes from the front much more easily.



