# Resources
### Java Docs
* https://docs.oracle.com/javase/tutorial/java/concepts/
* Objects - https://docs.oracle.com/javase/tutorial/java/concepts/object.html
* Classes - https://docs.oracle.com/javase/tutorial/java/concepts/class.html
* Inheritance - https://docs.oracle.com/javase/tutorial/java/concepts/inheritance.html
* Interface - https://docs.oracle.com/javase/tutorial/java/concepts/interface.html

# Definitions
### Object
* 'software bundle of related state and behavior'
* 'objects share two characteristics: They all have state and behavior.'
* 'An object stores its state in fields (variables in some programming languages)  and exposes its behavior through methods'

### Class
* 'a blueprint or prototype from which objects are created'
* This 'class does not contain a main method... creating and using new Bicycle objects belongs to some other class in your application.'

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
* 'When a class implements an interface, it promises to provide the behavior published by that interface'
* 'Methods form the object's interface with the outside world'
* 'an interface is a group of related methods with empty bodies.'

An interface that specifies a bicycle's behavior:
```
interface Bicycle {

    //  wheel revolutions per minute
    void changeCadence(int newValue);

    void changeGear(int newValue);

    void speedUp(int increment);

    void applyBrakes(int decrement);
}
```

To use the interface, use the word `implements`
```
class ACMEBicycle implements Bicycle {

    int cadence = 0;
    int speed = 0;
    int gear = 1;

   // The compiler will now require that methods
   // changeCadence, changeGear, speedUp, and applyBrakes
   // all be implemented. Compilation will fail if those
   // methods are missing from this class.

    void changeCadence(int newValue) {
         cadence = newValue;
    }

    void changeGear(int newValue) {
         gear = newValue;
    }

    void speedUp(int increment) {
         speed = speed + increment;   
    }

    void applyBrakes(int decrement) {
         speed = speed - decrement;
    }

    void printStates() {
         System.out.println("cadence:" +
             cadence + " speed:" + 
             speed + " gear:" + gear);
    }
}
```

### Package
* 'a namespace for organizing classes and interfaces in a logical manner'

### Data Encapsulation
* 'Hiding internal state and requiring all interaction to be performed through an object's methods'