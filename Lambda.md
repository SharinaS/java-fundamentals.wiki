What is a Lambda in Java:
* An arrow function 
* (makes an anonymous class)
* More simply, it's a function

We make lots of lambdas instead of one big server. 

This idea of having stuff running in the cloud is common inside every cloud provider. Azure and Google and Firebase all call this same thing "cloud functions." AWS calls it "[lambda](https://aws.amazon.com/lambda/)."

Lambdas scale well. 

Language lambdas are written in: 
* When making a lambda function on AWS, don't use Java (it's not good for making tiny functions). Use python or JS. 

For guidance on creating a function on AWS:
[Front Row on Nov 6](https://frontrowviews.com/Home/Event/Play/5d76a971bdb9b10d0cb5ce49#), at about 3:40pmish.

With Lambdas, we can have them trigger them not just through something coming in over HTTP, but also:
* Lambdas that will automatically run if theres a change in a dynamoDB table
  * A change in an S3 bucket
  * A new Task created, and a lambda will automatically send a new push notification that a task was created.

We trigger lambdas within the creation of the lambda, such as the dynamoDB.

## Pop Quiz: 
Server
* A thing that listens for requests and sends responses
* To determine what code runs, the server listens for a method of request (GET, POST) and a path
* When a request happens, some code runs.

Difference between a class and an object
* A class is the blueprint for the object.
* Object is the instance of a class.

Access modifiers in Java
* protected - anything within the same package can be accessed
* public  - anything can access the stuff 
* private - only within that class can access things 
* package-protected - like protected, just changes how subclasses interact with that class

# More Resources
[Lecture for Java d9 Cohort](https://frontrowviews.com/Home/Event/Play/5e1929feeee6d91a185440ee) on March 2, 2020 at Code Fellows from 3:05pm onward on AWS Lambdas.