# What is Gradle
* A tool
* Runs behind the scenes
* Used to run code
* Gradle is a build system; it's an [open source build automation tool](https://docs.gradle.org/current/userguide/what_is_gradle.html) that runs on the [JVM](https://www.geeksforgeeks.org/jvm-works-jvm-architecture/). The Java Development Kit (JDK) must be installed in order to use it. 

# Gradle's jobs
* Deals with dependencies in code
* It does some of the work of compiling our code
* Runs our code
* Tests our code

### Gradle is like npm working with Node

# Commands to use with gradlew on the terminal
### Check what gradlew can do
```
./gradlew tasks
```
### Run a Gradle **application** from the terminal
Use for an app, not a library
```
./gradlew run
```
### Test a Gradle library from the terminal
Use for a library
```
./gradlew test
```
### If Java application is written so that it can be run from the command line with arguments:
```
./gradlew run --args 'argument-one argument-two argument-three' 
```
If you wish to not include a particular argument, as long as you wrote an if statement regarding that argument, simply write `no` in place of that argument.
```
./gradlew run --args 'argument-one argument-two no'
```

# Difference between javac and gradle
Will automatically find dependencies and link them up in the right ways, so the code runs. Without gradle, you have to do all this manually.

# Differences between applications and libraries:
## Applications
Application exists to be run, and it then does something. 

Can tell if an application does something because it has a main method. 

## Libraries
A library is a bunch of code that can be used by other things, such as other libraries or applications. 

A library has no main method, because it's job is to be used by other code. We test the code by writing Junit4 tests.

# Another build system: Maven
* Gradle is preferred b/c it is better with cross-platform development
* Gradle is the default build tool for android development
* Maven has been around for longer
* Does inherit ways of working from Maven.

# New Gradle project Steps
## To Make an Application:
### Quick intructions:
1. Make a directory you want to put the app into
2. gradle init --type java-application
3. Choose default values 

For example, the instructions to create a new Gradle project could be something like: Within the java-fundamentals repo, create a directory named inheritance. cd into that directory, and run gradle init --type java-library.

## First step:
Run `gradle init` in main directory to start a new project

## Initializing comes next:
When initializing, it asks what kind of project: The correct answer is never Basic nor Gradle plugin. It will always be an application or a library. 

## Choose implementation Language
Java

## Choose Build Script
Groovy is a good answer; it's the default.

## Choose test framework
Choose JUnit4

## Project name and source package
The default is the name of the directory you are currently in.

## Check out the code in VS Code (in the terminal: `code .`)
### Gradle automatically creates some files:
* .gitignore
* Gradlew (proncounced gradle-w) - an executable file on non-windows platforms
* Gradlew.bat - this is an executable file on windows.
* build.gradle (like package.json file in JavaScript) - automatically creates a plugin section, repositories (looks for dependencies in here), dependencies (lists out the things the code depends on, and by default there are three: api gives math abilities, guava for data structures, testImplementation for testing). 
* When we **add dependencies**, we write them in manually to the build.gradle file and it will be automatically added in this way. 

### Directories that are created
* Library.java file is about 4 levels deep src>main>java>gradlePractice. 
* test directory is also created, and within it is a LibraryTest.java, which is where our tests will live. Gradle automatically generates a single method, with a test called testSomeLibraryMethod(). 

### Tests 
* Tests assert things about how our code should work
* first argument is a helpful human readable message about what we are asserting, such as a string that says, "someLibraryMethod should return 'true'"
* ... the second argument is what we are trying to test, such as classUnderTest.someLibraryMethod());
* IntelliJ, an IDE, is used for testing. 

```
./gradlew test
```

There is one test that is written in for you upon setting up Gradle. 

# Troubleshooting
## Permission Denied
If the project was generated on Windows, and you're trying to test the code, for example, with `./gradlew test`, there's a chance that the gradlew file won't be executable on Linux/Unix. So, if someone used a PC, wrote the code, and then you, on a Mac, are trying to evaluate the code and the unit testing, you'll get a message in your terminal with something like, ***"permission denied."***

To solve this we should chmod +x the gradlew file (if it exists) before calling it.
```
chmod +x gradlew
```
Then, 
```
./gradlew test
```
## Gradle not running... 
after opening someone else's project with some weird error within IntelliJ
In terminal, try running 
```
gradle wrapper
``` 

### More things that Gradle can Do
Find out the things gradlew can do for you by typing in:
```
./gradlew tasks
```
# More about Gradle Init
Never write Gradle init more than once. After that, gradlew is used for any future downloads into project, to keep the correct version up to date. For example, gradle init has been run already for the code challenges directory at https://github.com/SharinaS/data-structures-and-algorithms. Once gradle init is run, it creates the correct wrapper. 

Never write package names in camelcase. When creating Java repos and projects with Gradle, do not use capitals.

# IntelliJ IDE
Open manually to get the GUI. Opening from the command line may or may not work properly. 

### Import Project
### Select directory with existing sources
go into the level with a gradle build script - the directory where we ran gradle init. Must be at the root of the project. 
### Import Project
Import project from external model, Gradle, then click finish
### Check code
Note that test directory LibraryTest.java has little play buttons now. Can run the method called LibraryTest.

# Resources
[About Gradle and the wrapper](https://docs.gradle.org/current/userguide/gradle_wrapper.html)