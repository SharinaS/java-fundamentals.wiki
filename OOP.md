Steps for converting functional code into OOP with modularity. Note, it is perfectly fine to start with functionally built code. As in, you have starting code that runs as you expect it to. 

## 1. Create a class where the instances come from (makes a new file)
### Look at main (public static void main(String[] args) throws IOException {})
Consider where files should come from. Either grab that from args or have it as a string. 

Goal is to use that file to fill in data in some bitmap instance. Goal is to create a class so we can create individual bitmap objects that know all the data to be that bitmap, and be able to do things for the program. In other words, create a bitmap instance that uses a file's data.

Note that when we define a class we define our desired datatype. 

Can create a bitmap instance and then use option-enter (on mac) to have IntelliJ provide the option to create a class file.

## 2. Map out the organization within the class
### Organization within the class:
// instance variables
// constructor
// instance methods
// class variables and methods can go either at the very top or very bottom

## 3. Make a constructor within the class 
(it will be empty for a moment)

## 4. Create instance method(s)
To call a method like convertToGrayscale on a file, like a bitmap, we have to define a convertToGrayScale instance method in the class, such as BitMap. So, in the BitMap class, we need to have a convertToGrayScale method if we want to be able to call it.

In other words, to call a method on a class instance over in main, we have to define a class instance method in the class file. 

Name appropriately, after thinking about if the method needs to return anything or just do something, like transform a bitmap (in which case it will be a public void).

### static
Anything that does not have the word `static` is an instance method. 

Things that have the word `static` are class methods