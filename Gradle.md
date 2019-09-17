## What is Gradle
* A tool
* Runs behind the scenes
* Used to run code
Gradle is a build system. 

### Gradle's jobs
* Deals with dependencies in code
* It does some of the work of compiling our code
* Runs our code
* Tests our code

### Gradle is like npm working with Node


### Difference between javac and gradle
Will automatically find dependencies and link them up in the right ways, so the code runs. Without gradle, you have to do all this manually.

### Another build system: Maven
* Gradle is preferred b/c it is better with cross-platform development
* Gradle is the default build tool for android development
* Maven has been around for longer
* Does inherit ways of working from Maven.

# New Gradle project Steps
## First step:
Run `gradle init` in main directory to start a new project

## Initializing comes next:
When initializing, it asks what kind of project: The correct answer is never basic nor gradle plugin. It will always be an app or a library.

### Differences between applications and libraries:
Application exists to be run, and it then does something. Can tell if an application does something if it has a main method. 

A library is a bunch of code that can be used by other things, such as other libraries or applications. A library has no main method, because it's job is to be used by other code. 
