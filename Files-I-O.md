# Resources: 
### Java Docs: 
https://docs.oracle.com/javase/tutorial/essential/io/fileio.html

* Note that there is a list of Methods and Descriptions available, such as for Scanner and Next()

## Scanner
https://docs.oracle.com/javase/7/docs/api/java/util/Scanner.html
* a super simple way to read a file
* Using .hasNextLine will reveal line by line
* Using .hasNext will print out a word on each line.

### Exceptions
Must deal with exceptions thrown when trying to access a file. Can catch the exception that is thrown and do own error handling with a try/catch block.
* Can have multiple catch blocks for various exceptions. Good to have specific error handling for each exception.
* See example from lecture at Code Fellows on reading through a text file (Alice in Wonderland): https://github.com/codefellows/seattle-java-401d6/blob/master/class-03/alice/src/main/java/alice/App.java