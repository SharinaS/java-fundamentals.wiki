## Hash Table versus Hash Map
yeeeah... these are pretty much the same thing. 

Meanwhile hashsets are similar, but different.  

## Time Complexity
Hash tables are super fast!
* Adding data is O(1)
* Looking up data is O(1)

If everything ends up in the same bucket, though it'll take O(n) time, which is bad.

It's worth building a complicated data structure so everything can be very very fast!

It's very common in interviews for interviewer to ask - when you start to use a hashmap to solve a problem - if it is always constant time. This is when you spit back, well, no, expected yes, but in the very worst case everything will hash to the very same thing, and in that case the time complexity reduces to O(n).

## Hashtable
Data is stored in an array. Inside the array are linked lists. Each head of the linked list starts at null. See [lecture drawing](https://github.com/codefellows/seattle-java-401d6/tree/master/class-30) for a visual.

A Hashtable uses key value pairs. Every node, or bucket, has key value pairs. Allows a key to be stored and have the value quickly accessible through a “hash.” Time complexity for lookup is O(1). 

### Hash 
String converted to a number to determine the index of the array. Requires a hashing function (see below)

### Bucket 
Each index of the hashtable array contains a “bucket”

### Collision 
When more than one key gets hashed to the same hashtable location. Solve collisions by initialize a ## LinkedList in each bucket, so if more than one key is resolved to the same index in the array, their key/value pair is stored as a node.

## load factor
... tells us how full the hash table is. A hash table can start with a few buckets, calculate it’s own load factor and therefore know when to add more buckets to itself to accommodate more data. 

The space hash tables take up is more than O(n). The backing array is usually bigger than the number of data items, because you want to make sure that there is plenty of space to reduce collisions. You never want the load factor to be more than 2/3 full. 

Load factor is in percentage, or decimal. 

## A hash function 
... takes a key and returns an integer. The integer determines where the key/value pair should be placed in the array. As in, we need an index, or a bucket, to add the value to. 

### Create a hash, where the key is turned into a numeric value:
* Add or multiply all the ASCII values together
* Multiply the sum or product by a prime number, ie 599
* Get the product modulo by array size, or the number of buckets. 
* Insert into the array at that index

### Store value in Hash Map:
* accept a key
* calculate the hash of the key
* use modulus to convert the hash into an array index
* store the key with the value by appending both to the end of a linked list.

### Read value in Hash Map: .get("knowledge")
* accept a key
* calculate the hash of the key
* use modulus to convert the hash into an array index
* use the array index to access the short LinkedList representing the bucket.

## Methods:
* Add()
* Find() / get()
* Contains() 
* GetHash() <--- this should be a private method


# Resources
[Hashtables from Code Fellows](https://codefellows.github.io/common_curriculum/data_structures_and_algorithms/Code_401/class-30/resources/Hashtables.html)

[Introduction to Hash Tables](https://www.youtube.com/watch?v=MfhjkfocRR0)

[Basics of Hash Tables](https://www.hackerearth.com/practice/data-structures/hash-tables/basics-of-hash-tables/tutorial/)

Hash Table from Wikipedia: https://en.wikipedia.org/wiki/Hash_table

[Hash table doc](https://docs.oracle.com/javase/8/docs/api/java/util/Hashtable.html)

### Lecture nodes and Code on Implementing a Hash Table from Code401-java-d6
[My code implementation](https://github.com/SharinaS/data-structures-and-algorithms/tree/master/code401Challenges/src/main/java/code401Challenges/hashtable)

[Code review notes from October 28, 2019](https://github.com/codefellows/seattle-java-401d6/tree/master/class-31)

[FrontRow from October 28, 2019](https://frontrowviews.com/Home/Event/Play/5d76a96ebdb9b10d0cb5ce10)

### Code Challenge Tree Intersection
[FrontRow from October 30, 2019, Code Review of TreeIntersection Code Challenge](https://frontrowviews.com/Home/Event/Play/5d76a96ebdb9b10d0cb5ce1c)

[TreeIntersection Code Challenge](https://github.com/SharinaS/data-structures-and-algorithms/blob/master/code401Challenges/src/main/java/code401Challenges/hashtable/TreeIntersection.java)
