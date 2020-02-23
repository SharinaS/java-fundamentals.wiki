The Code Example referenced here is from Code Fellows lecture on October 24 that builds upon the [Buy Cheap Things app](https://github.com/codefellows/seattle-java-401d6/tree/master/class-29)

Goal: 
1. Add an item within the app and see it update 

To store items, we use a [Room Persistence Library](https://developer.android.com/topic/libraries/architecture/room), which uses SQLite. This is a database that lives on each user's phone. 

Directions on the database are found in the [Android docs](https://developer.android.com/training/data-storage/room/defining-data)

A Room has the Room Database, the Data Access Objects (DAO) and Entities

## Dependencies needed
Go to Gradle script and add dependencies for room

## Go to BuyableItem.java
Add @Entity annotation. Entities need an id, which goes within the public class BuyableItem. 
```
@PrimaryKey(autoGenerate = true)
private long id;
```
Can add @ColumnInfo() for future apps to change column name if needed, by the way (not applicable to this example)

## Make a BuyableItemDao.java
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

## Create the database
Declare which classes interacts with the database, and it manages the rest.

Create another class called AppDatabase, and it's an abstract class. 

You provide what entities belong to it in an array. Important - specify the version, which will then be updated later when you modify the database. 
```
@Database (entities = {BuyableItem.class}, version = 1)
public abstract class AppDatabase {
}
```

## Go to BuyableItem.java and generate getters and setters.

## Go to MainActivity to implement the database
Create the Database db
```
public AppDatabase db;
```

Go to onCreate, and specify that everytime app is created, there is 1 database to be created
```
db = Room.databaseBuilder(getApplicationContext(), AppDatabase.class, "buy_cheap_stuff").build();
```
Note that the above is based on a BUILDER PATTERN. 

After building all this, a schema should be set up. Everytime you update the version of the database, you end up making a new schema file, so this is great for database migrations. 

## Add stuff to a database
In MainActivity, take the typed in itmes and set to a variable:
```
BuyableItem b1 = new BuyableItem("gold paperclip", 1000000);
```

Then, add that item to the database. 
```
db.buyableItemDao().addItem(b1);
```

When we select things out of a database using a Dao, those things come back as an array.

Now, delete those hardcoded items from the code, because otherwise, b1 will be added to the database every time you run the app, and you'll get lots of gold paperclips.

## Add Something to the db through the app.
In MainActivity:
```
BuyableItem newItem = new BuyableItem(enteredItemName, 100000); <---- makes the item
db.buyableItemDao().addItem(newItem) <---- saves the item
```

## Set up a way to update the app every time something is added to the app
All occurs in the MainActivity

Tell the recycler view to show the thing that just got updated.

Go to the BuyableItemDao.java and note the order by desc. 

All this added code in MainActivity sets it up so items are added to the linkedlist and pulled from the linked list, to reduce the number of queries that are needed for the database every time someone adds something. 