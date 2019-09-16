## Under the hood:
* There will be much that is not understood... yet... but knowing how to use it is more important initially.
* Java is not a scripting language. It isn't built with the goal of running a small bit of code. 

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

