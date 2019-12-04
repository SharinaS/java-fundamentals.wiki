These are some questions that are from a list provided by Code Fellows during my training in summer-fall 2019.

# 201 (JavaScript)
## Question: Describe the difference between a function declaration and a function expression.
### Function Declaration 
A function with a name, such as this one written in JavaScript:
```
function allTheCats() {};
```
Function declarations have hoisting.
* Hoisting is when objects are initialized when the code is compiled, so they are available anywhere in the file. 

Function declarations are useful when the function needs to be available to the global scope.

### Function Expression
A function expression can have its name omitted, which makes that function anonymous:
```
const allTheCats = function() {}
```
In ES6 syntax, the anonymous function can be written like: 
```
const allTheCats = () => {}
```

Function expressions are not hoisted, as in, they are only available after they are created. This is helpful so as to not pollute the global scope. They are used and immediately forgotten. 

**Immediately Invoked Function Expressions - IIFE**

This is a function that is created at the same time it's called. You can write the IIFE like this:
```
(function() => {})()
```
Or really simply, like this:
```
(() => {})()
```

## Question: Explain the concept of separation of concerns as pertains to web development, and the roles of HTML, CSS, and JavaScript.
Separation of concerns refers to the design principle that every language or technology has its own job to do. Concern specifically refers to a set of information impacting the code of a computer program. 

HTML defines the structure and organization of the webpage, CSS takes care of design, and JavaScript deals with how the content interacts and behaves with the user. 

## Define the term semantic HTML, give a few examples of semantic tags in HTML, and why we use them whenever possible.
Semantic HTML is the use of elements that clearly define what they are and what they are used for. 

### Semantic HTML
Used in HTML5
```
<form>
<table>
<article>
<aside>
<footer>
<header>
<nav>
```
### Non-semantic HTML
Often uses the id or class to indicate what it's being used for.
```
<div>
<span>
```

## Describe OOP (Object Oriented Programming) including how prototype chains work.
In OOP, the data and the functions are written so no other part of the code can access the data except for the function. 

### There are four principles of OOP, besides the class and the object:
Encapsulation

Abstraction

Inheritance

**Polymorphism ("many shapes" in Greek)**
* The ability in the language to differentiate between things with the same name. 
* In Java, the signature and declaration of an entity allows for polymorphism - as in, a function can take in two parameters, another function with the same name can take in three parameters, another function with the same name can take in three parameters with a different type (ie, double instead of int). [Geeks for Geeks writeup on Polymorphism](https://www.geeksforgeeks.org/object-oriented-programming-oops-concept-in-java/)
  * This is overloading in Java, where different methods can have the same name + different signatures where the input or type or both are different. See [Geeks for Geeks writeup on overloading](https://www.geeksforgeeks.org/overloading-in-java/).

* An interface can also be written, so it acts like a parent with common methods. Each (child) class can then implement it's own version of those methods. 
  * Can then treat each child class as the same type of object, because they all inherit the parent Interface, which creates commonality between them all. See more on this specifically on [freecodecamp](https://www.freecodecamp.org/news/object-oriented-programming-concepts-21bb035f7260/).
  * Example, where the interface has the common methods that the other classes can then use in their own way:
```
Interface Figure
  calculateSurface()
  calculatePerimeter()
Class Triangle
Class Circle
Class Rectangle
```
  * This is overriding in Java - where a child class implements a method -in its own needed way - that is already implemented in a parent class. The method should have the same name, same parameters and same return type. More info on interfaces, implementing and extending at [Tutorialspoint](https://www.tutorialspoint.com/java/java_interfaces.htm).


## How could you create new instances of an object?
What does the keyword ‘this’ belong to in OOP?
Talk about Built-In Objects including a. Browser Object Model, b. Document Object Model c. Global Javascript Objects
When a user interacts with the HTML on a web page, there are three steps involved in getting it to trigger the JavaScript code. Together these steps are event handling. Describe these three steps.
What does JavaScript’s JSON object do to JSON data and what does it convert a JavaScript object into?

# 301
Explain why we use templating in web development.
Describe the difference between imperative and declarative programming styles.

# 401
What is “state”?
Imagine I have no knowledge of web application development. Describe an example of client/server architecture for me.
In as much detail as you can manage, describe what happens when I type a link into my address bar and hit “enter”
A potential client comes to you with an idea for a web application, but no knowledge of how to implement it. Walk them through what you, as a developer, would recommend that they do to implement their idea into production. Include estimates of time and point out where they may expect to incur costs. Make sure you justify every decision; remember that your client has no technical knowledge, only an idea. You want to give them confidence that their idea can be implemented and work without imploding.

# Python
Why does a Python dictionary have O(1) lookup time?
What is a “generator” and when might it be useful? If you can, build one for me that demonstrates its usefulness.
JavaScript
Explain Node’s event loop
What is a Javascript Promise?
What is the difference between a Binary Tree and a Binary Search Tree?
What is a Binary Heap?
What’s the difference between ES5 and ES6?
What is Webpack?
Explain the difference between a library and a framework.
What is “state”?
Explain the difference between application state and view state?
What’s the difference between a Javascript ES6 class and a ES5 constructor function?

# ASP.NET
List and describe the OOP Principles. How are they different from each other?
Describe Dependency Injection. If possible describe the request pipeline? What design pattern does it represent? Why is it useful?
What is the difference between ‘overriding’ and ‘overloading’ a method?
Explain the Garbage Collector? What triggers the GC? Explain the Generations?
What is Entity Framework?
What is the difference between .NET and Asp.NET?
Why is .NET Core different from the older versions of .NET?
What are Generics? Non-Generics? Why/when do you use them?
What are interfaces? Why do we use them? How are they different than abstract classes?

# Java
What are the different access modifiers in Java?
What differentiates a class, an abstract class, and an interface? Why would you choose to use each one?
How can you pass a function as an argument to a method in Java?
What is the difference between an application and a library?
What is compiling code?
What is the JVM?
How is the JRE different from the JDK?
What does the word static mean? final? transient?
What’s the difference between int and Integer? Which is more efficient to store in an array, and why?

# General Q’s
How does the internet work?
When a user types in google.com in their bar, what is happening under the hood?
If your homepage is taking 10 seconds to load, how would you debug that?
If you have a SQL database where you only want to fetch records that start with T, but you have 20 million records, how do you avoid iterating over all 20 million records?
How are a GET and POST structured differently?

# Resources Used and Read
Listed in order of question.
* [When to use a function declaration vs. a function expression](https://www.freecodecamp.org/news/when-to-use-a-function-declarations-vs-a-function-expression-70f15152a0a0/)