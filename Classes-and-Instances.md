# Class
* A blueprint or a template
* Everything is built by a class somewhere that has certain properties
* Class is the bakery; it's a building separate from making pastries

### Making a class
* Plan what has to be in the class ahead of writing the code

## The Classes Job:
* To set up the things that make an object unique
* A place to set up details about all related objects, including what is true all the objects, and what is unique about the objects. A class might say, dough goes into the danish, no matter what flavor of danish. It also provides the details that it's a blueberry danish versus cheese danish
* Sets up behavior for instances. 

# Instance
* Objects in Java are always instances of classes, by definition
* Object are the danish to the bakery.

# Example
If you have 3 different danishes, identify their differences
* creamcheese flavor, circular shape, 20 minutes cooking time
* blueberry flavor, triangle shape, 10 minutes cooking time
* cinnamon danish, swirl shape, 600 minutes cooking time

## In a file called Danish.java:
```
public class Danish {
    // pick out the unique characteristics about the danish
    String flavor;
    String shape;
    _// choose an datatype that is big enough, but not too big to conserve memory. Check the range of a primitive type. A byte is too small, but a short is plenty. _ 
    Short cookTime;

   _// must write a method to construct danishes. Name of the function will be the same name as the class_
   _// basic template: public static Type NameOfMethod(params)_
    public Danish Danish () { <--- this is the long way of writing it, and it's never written this way.
    } 
   _ // The real way to write it, so everyone knows it's a constructor: it has public  and nameOfClass/nameOfInstance_
    public Danish (String flavor, String shape, Short cookTime) {
    this.flavor = flavor;
    this.shape = shape;
    this.cookTime = cookTime;
    }
   
}
```

## In another file, called Bakery.java:
```
public class Bakery {
    public static void main( String[] args) {

        new Danish("cheese", "circular", 20);
    }
}
```





