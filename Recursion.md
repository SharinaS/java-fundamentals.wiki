
## Anatomy of Recursion
### Base case:
When the problem we're trying to solve is so small, we already know the answer and there's nothing left to do. We do not call the method recursively in the base case. 
### Recursive area of work:
1. Take care of the current value
2. Recursively call the method to solve a slightly smaller version of the same problem... may involve a "recursive leap of faith"

## Linked Lists and Recursion
When doing linked lists and recursion, you write your recursive methods to take in and return the nodes, not the list itself.

When dealing with lots of pointers in the code, especially when there are temps in the code, consider recursion!

## Performance
The stack takes up space in the computer. Recursion increases the stack space, in terms of stack frames, so this can be a downside. If you have a horribly long linked list, you can get a stack overflow in recursion. 

# Resources
### Code Example from Code401 Java Michelle Fereirrae
https://github.com/codefellows/seattle-java-401d6/tree/master/class-09
### My trees wiki
https://github.com/SharinaS/java-fundamentals/wiki/Trees
