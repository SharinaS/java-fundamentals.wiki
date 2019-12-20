One class getting all the behavior from another class.

The only time we use inheritance is when one class is a special type of another class.

* this class is a special type of that class.
* square is a special type of rectangle
* dollars is a special type of money
* donuts is a special type of pastry

## Classes can work together - this is more common than pure inheritance!
### Example
* LinkedList class uses the Node class
* LinkedList class has a Node as an instance variable.

# Demo on Inheritance and Kittens
See https://github.com/codefellows/seattle-java-401d6/tree/master/class-06
1. gradle init --type java-library
2. create new java class, called Cat (new --> java class)
3. Now we have a Library.java and a Cat.java
4. Make a junit test file with highlighting file name and hitting control + enter? 


// create some cats (note that instance variables would be things like eye color or fur color)

make a constructor function: 
code > generate > constructor 

make method from test code
alt + enter while highlighting red method word

# Object class
This is the parent class of every single Java class. Check out more about the Object class on the [oracle Java docs](https://docs.oracle.com/javase/7/docs/api/java/lang/Object.html).

Because of the object class, every single class in Java will have the methods that come with the object class.
* toString() comes from the object class.
* Every class secretly extends from Object.

# @Override
The annotation lets you know if you THINK you're overriding something, but you're not. This helps you because if you're trying to override something and you accidentally type the wrong thing in a method name, it will show an error. It will break your code if you're not actually overriding. 

Because the toString() method comes from the object class, you write the annotation @Override above it. This is optional, but it improves readability... and the annotation lets you know whether you are actually overriding when you think you are overriding. 

# Instances of a subclass
`Cat kathy = new Bobcat();`  <---- Cat is the super. Bobcat is a child class.

You can always assign an instance of a subclass to a variable whose type is the superclass. It can act like the parent class, but because the variable is more generic, Java forgets that it can be more special and act like a bobcat. 


# Resources:
* Demo code from lecture on inheritance, which includes classes and tests: https://github.com/SharinaS/seattle-java-401d6/tree/master/class-06/demo/src
* My Wiki on OOP: https://github.com/SharinaS/java-fundamentals/wiki/OOP---About
* FrontRow, if you have access, lecture 6: https://frontrowviews.com/Home/Event/Play/5d76a964bdb9b10d0cb5cd60#