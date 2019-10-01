# Class Demo from: https://github.com/codefellows/seattle-java-401d6/tree/master/class-12

## Get DB dependencies 
(Tell Spring to connect with Postgres)

### Two key dependencies
(1) JPA - the data storage integration package
* java can integrate with any database
* It's the java persistance API
* Makes modular apps nicely

(2) PostgreSQL

Copy-paste dependencies from lab instructions (see link above) 
Import gradle changes

### Change the architecture if needed:
Create a package called models and a package for controllers and put appropriate files into each package

Add @Entity on top of the class and an id to our instance variables.
```
@Entity
public class Album {
  @Id
  @GeneratedValue(strategy = GenerationType.IDENTITY)
  Long id;
  public String emotionName 

```

## application properties within resources
```
spring.datasource.url=jdbc:postgresql://localhost:5432/emotions <----- note that the last line is the database name
spring.datasource.username=ncarignan
spring.datasource.password=password
```

## Go to psql shell
make a database
```
psql
CREATE DATABASE emotions;
\c emotions 
\dt
```