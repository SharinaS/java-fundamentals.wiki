# Relationships
## One to One
Annotation: @OneToOne

Create instances, persist both instances, establish the relationship

## One to Many
### Class demo within songr app
https://github.com/codefellows/seattle-java-401d6/tree/master/class-13

### Class demo from Code Fellows 401Javad6 - dragons app with one to many
https://github.com/codefellows/seattle-java-401d6/tree/master/class-17/dragons

### Annotation: @OneToMany and @ManyToOne
* Example: Like our restaurants to our review class.
* These two choices indicate that one of this versus many to one. 
* When you get it wrong, you'll get an error, that something that JPA can't turn the one to a list, or something.

## Many to Many
Most common in the world

[Lecture example from Code Fellows 401d6](https://github.com/codefellows/seattle-java-401d6/tree/master/class-18) for many to many relationship with many dragons to many quests.

[Many to many relationship with dragons app in Javad9](https://github.com/codefellows/seattle-java-401d9/tree/master/class-18/dragons) on January 29, 2020

[Many to many relationship with Restaurants](https://github.com/codefellows/seattle-java-401d9/tree/master/class-19) on January 30, 2020 as a review of concepts

[My codefellowship app](https://github.com/sharinas/codefellowship) that has a many to many relationship between users (posters of posts, and readers of posts)




### Annotations needed: 
* @ManyToMany
* @JoinTable
* @JoinColumn
### Example:
An employee can have many projects, while a project may have multiple employees working on it. The employee table would have `employee_id` as a primary key, the project table would have `project_id`, and a required join table would be made, called 'employee_project.'

### The Join Table
Code snippit from https://www.baeldung.com/hibernate-many-to-many:
```
@ManyToMany(cascade = { CascadeType.ALL })
    @JoinTable(
        name = "Employee_Project", 
        joinColumns = { @JoinColumn(name = "employee_id") }, 
        inverseJoinColumns = { @JoinColumn(name = "project_id") }
    )
```



# What is a repository?
* The things that let us interact with the data in the database
* PostGres acts as a server to our app, by the way. 
* a repository acts as a client to postgres.
* "JpaRepository is JPA specific extension of Repository. It contains the full API of CrudRepository and PagingAndSortingRepository. So it contains API for basic CRUD operations and also API for pagination and sorting." - from [a Spring Boot JpaRepository tutorial](http://zetcode.com/springboot/jparepository/).

# Resources:
## Making relationships and testing relationships: 
https://www.baeldung.com/spring-data-rest-relationships

## Class Demo on Database Relationships:
### songr application demo with class Reason:
* https://github.com/codefellows/seattle-java-401d6/tree/master/class-13

### My own albums project 
* Main page has title and image, both linkable
* When linked to title, a new page opens that has that particular albums info. User can add in more songs for each album (one to many relationship)

### System Primer
https://github.com/donnemartin/system-design-primer

### Hibernate Many to Many: Annotation Tutorial
https://www.baeldung.com/hibernate-many-to-many

