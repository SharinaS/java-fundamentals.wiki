The Code Example referenced here is from Code Fellows lecture on October 24

Goal: 
1. Add an item within the app and see it update 

To store items, we use a [Room Persistence Library](https://developer.android.com/topic/libraries/architecture/room), which uses SQLite. This is a database that lives on each user's phone. 

A Room has the Room Database, the Data Access Objects (DAO) and Entities

### Dependencies needed
Go to Gradle script and add dependencies for room

### Go to BuyableItem.java
Add @Entity annotation. Entities need an id, which goes within the public class BuyableItem. 
```
@PrimaryKey(autoGenerate = true)
private long id;
```
Can add @ColumnInfo() for future apps to change column name if needed, by the way (not applicable to this example)

### Make a BuyableItemDao.java
It's an interface that needs to be made.

Create a Query:
```
@Query("SELECT * FROM buyableitem")
List<BuyableItem> getAll();
```
This will pull stuff out of the database and return a list of buyable items.

Make a second Query that will return a list of buyable items by name:
```
@Query("SELECT * FROM buyableitem WHERE task_title =:title")
List<BuyableItem> getItemsByName(String title);
```
Remember, setters allow you to set stuff. Create an @Insert (It will expect a buyable item and will take care of all insertions), @Update and @Delete. 

### Create the database
Declare which classes interacts with the database, and it manages the rest.

Create another class called AppDatabase, and it's an abstract class. 

You provide what entities belong to it in an array. Important - specify the version, which will then be updated later when you modify the database. 
```
@Database (entities = {BuyableItem.class}, version = 1)
public abstract class AppDatabase {
}
```