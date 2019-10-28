# Resources
### Reading
* https://dev.to/dangolant/things-i-brushed-up-on-this-week-the-http-request-lifecycle-

This resource supplies code on how to read code on a website and print it out to the console:
* https://www.baeldung.com/java-http-request

### Class notes
internetDemo:
* https://github.com/codefellows/seattle-java-401d6/tree/master/class-09

### What-Happens-When 
An attempt to answer the age-old interview question: "What happens when you type google.com into your browser and press enter?
* https://github.com/alex/what-happens-when

### See also: 
* My wiki on System Design - https://github.com/SharinaS/java-fundamentals/wiki/System-Design

# Real life Occurrences of HTTP Requests
1. As a user on a computer
2. Using Ajax
```
$.ajax({method: "GET", url: "webiste", success: (data) => console.log(data)})
```
3. Superagent
4. Postman (post requests)
5. Java

# When you want to make a web request, what do you need to know?
* URL
* Method (GET, POST)
* What to do afterwards - the callback
* HTTP URL Connection, Superagent, OkHTTP in Java 

See also, my wiki on The Internet, specifically regarding OkHTTP