# Relationships
## One to One
Annotation: @OneToOne

Create instances, persist both instances, establish the relationship

## One to Many
### Class demo within songr app
https://github.com/codefellows/seattle-java-401d6/tree/master/class-13

### Annotation: @OneToMany and @ManyToOne
* Example: Like our restaurants to our review class.
* These two choices indicate that one of this versus many to one. 
* When you get it wrong, you'll get an error, that something that JPA can't turn the one to a list, or something.

## Many to Many
Annotation: @ManyToMany
* Most common in the world

# What is a repository?
* The things that let us interact with the data in the database
* PostGres acts as a server to our app, by the way. 
* a repository acts as a client to postgres.

# Resources:
## Making relationships and testing relationships: 
https://www.baeldung.com/spring-data-rest-relationships

## Class Demo on Database Relationships:
songr application demo with class Reason:
* https://github.com/codefellows/seattle-java-401d6/tree/master/class-13

## My own albums project 
* Main page has title and image, both linkable
* When linked to title, a new page opens that has that particular albums info. User can add in more songs for each album (one to many relationship)

## System Primer
https://github.com/donnemartin/system-design-primer

