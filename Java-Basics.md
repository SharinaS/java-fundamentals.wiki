## Under the hood:
* There will be much that is not understood... yet... but knowing how to use it is more important initially.
* Java is not a scripting language. It isn't built with the goal of running a small bit of code. 

## Imports
* In IntelliJ imports happen automatically 
* When not using IntelliJ, ie, the terminal and VS Code, you have to be attentive to imports
* Must import even things built into Java other than the absolute basics.

## Creating a Java File:
* file name matches exactly with class name.

### Setting up a class in the file
* public class FileNameExactly
* Running a file means running the main method. The main method always looks exactly like this:
`public static void main(String[] args) { }`
* Compiling can be done on the command line, with a javac + file_name. If there's no output, that's a good sign compiling went well, otherwise the alternative is an error. 
`$ javac Basics.java`
* run the code in the terminal after compiling by typing in `$ java Basics` <-- it just needs to know to run java Basics. Hint: Use tab to autocomplete when running the code.

### Writing a method
* For now, they always start with "public static"
* In a method declaration, you need to include a return type, as in, what type of data is being returned from this method... or void. 
* Then, need the name of the method, like isItSalmonSeason()
* Check if it should take in parameters, but anytime there are any variable whatsoever, you have to specify what type of data type, so a parameter looks like methodName(String month)
* If you write another method besides the main method, you have to call the second method within the primary method, since running a file means running the main method. 

# Equality
* Double equals (==) is checking if something is exactly the same string instance, including the location within memory. Double equals is fine for primitive data types, but not so otherwise. Testing same instances of a string class. Note that primitives are lowercase.
    if(month == "September") { 
        return true;
* Instead, `.equals` works well for objects (everything besides primitives). Testing if two things are of the same piece of data.
* Note that you cannot use `if month;` without being specific, because Java is all about specificity.

# Arrays in Java
* They are a fixed length, which will never change
* You have to make the array the correct size in the first place. Arrays are like a set of cabinets in a kitchen to fill up. You specify how long the array is by putting in a number within the square brackets of a new array
    String[] names = new String[3];
    names[0] = "Sharina";  // to fill up the array
* You must specify the type of data that goes in that array. Int array, String array. There is mostly no mixed arrays. 
* Another more common way to create an array: String array names equals new string array using curly braces. Within the curly braces we put the data we want to live within the array. Using this way lets Java determine how long the array is on its own. 

`String[] names = new String[]{"Michelle", "Nicholas", "Jeff"};`

# For Loops
* Note that instead of var or const in JavaScript, you write int, because you need to specify the type of data that is being used.
* Regarding scope, everything in Java is more block oriented.


