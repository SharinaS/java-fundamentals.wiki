Instead of copy-pasting, create a Directory inside of Templates, called Fragments.

Create an HTML file, called 'common', whose job is to hold a family of fragments. It's the common fragments to most pages in the app.

Store a nav block, or a div block, for example, into the common.html, within the body.
```
<nav th:fragment="nav"> <------ a new fragment
  <blah blah code>
  < more blah blah code here>

<div th:fragment="headerBar"> <--------- a new fragment
  <lalala code>
  <lalala code>
```

In the file we took the fragment from, we tell thymeleaf we want that fragment in a particular spot by creating a dummy div, with a path that says, go to fragments, to common.html, and use the nav fragment.  
```
<div th:replace=" fragments/common :: nav"> </div>
```
### For some code example from class, see:




