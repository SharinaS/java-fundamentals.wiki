# Resources
## Java Docs
* https://docs.oracle.com/javase/tutorial/java/concepts/
* Objects - https://docs.oracle.com/javase/tutorial/java/concepts/object.html
* Classes - https://docs.oracle.com/javase/tutorial/java/concepts/class.html

### Inheritance 
https://docs.oracle.com/javase/tutorial/java/concepts/inheritance.html
https://docs.oracle.com/javase/tutorial/java/IandI/subclasses.html

### Interface
https://docs.oracle.com/javase/tutorial/java/concepts/interface.html
https://docs.oracle.com/javase/tutorial/java/IandI/createinterface.html


# Definitions
### Object
* 'software bundle of related state and behavior'
* 'objects share two characteristics: They all have state and behavior.'
* 'An object stores its state in fields (variables in some programming languages)  and exposes its behavior through methods'

### Class
* 'a blueprint or prototype from which objects are created'
* This 'class does not contain a main method... creating and using new Bicycle objects belongs to some other class in your application.'
* An abstract class specifies implementation of some methods, but not others (it is not an interface... kinda between the interface and the class). You use the word extends to extend from an abstract class. 

### Object
Quote q = new Quote (); <---- q is an object... it's an instance of an object.

### Inheritance
* 'mechanism for organizing and structuring your software'
* 'classes inherit state and behavior from their superclasses'
*  'each class is allowed to have one direct superclass, and each superclass has the potential for an unlimited number of subclasses'

syntax for creating a subclass:
```
class MountainBike extends Bicycle {

    // new fields and methods defining 
    // a mountain bike would go here

}
```

### Interface
* It specifies methods without implementation (while a class implements methods, variables, etc). 
* 'When a class implements an interface, it promises to provide the behavior published by that interface'
* 'Methods form the object's interface with the outside world'
* 'an interface is a group of related methods with empty bodies.'
* To make an interface, use the keyword `interface` + its name: `interface Bicycle { }`
* To use the interface, use the keyword `implements` within the class declaration 
* 'If your class claims to implement an interface, all methods defined by that interface must appear in its source code before the class will successfully compile.'

### Package
* 'a namespace for organizing classes and interfaces in a logical manner'
* 'a namespace that organizes a set of related classes and interfaces'
* 'The Java platform provides... the "Application Programming Interface"' -- https://docs.oracle.com/javase/8/docs/api/index.html


### Data Encapsulation
* 'Hiding internal state and requiring all interaction to be performed through an object's methods'