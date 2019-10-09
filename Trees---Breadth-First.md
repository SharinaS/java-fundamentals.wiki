While Depth first works great with recursion, Breadth First needs a queue. 

Start by putting a node in a queue. while (queue is not empty), dequeue a node off, print it, then put its children in the queue.
```
while (!queue.isempty())
n = queue.dequeue()
print n
queue.enqueue n.left
queue.enqueue n.right
(if they are not null)
```

Queues are ordered, so breadth first order prints things in order. 

Will always do a depth first search when working with a binary search tree and when you know what you're looking for. 

DF vs BF:
* DF is great when you care about the path, and who's the parents and who's the children.
* BF is useful when you need to find something closest to the top fastest. File trees are a great example - you want to scan the top level documents first where you do most of your work.