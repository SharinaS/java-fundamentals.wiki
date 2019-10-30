# Resources
### Demo App Buildout for class Android App BuyCheapThings
Demo Code can be found [here](https://github.com/codefellows/seattle-java-401d6/tree/master/class-28), which notes are based on.

### Android Docs for RecyclerView
[Documentation](https://developer.android.com/guide/topics/ui/layout/recyclerview) is gold for creating the recyclerView, so reference it!

### Reading reference Making RecyclerView and Adapter 
[Michelle's RecyclerView and Adapter Reference](https://github.com/codefellows/seattle-java-401d6/blob/master/RecyclerViewReview.md)

### Demo  of an Android App of JacketFeatures
Creates a recyclerView with an Adapter - [Fantastic class demo](https://github.com/codefellows/seattle-java-401d6/tree/master/class-33)

FrontRow video of demo on October 30th, 2019 from about 3pm-4pm - [Front Row](https://frontrowviews.com/Home/Event/Play/5d76a96ebdb9b10d0cb5ce1c)


# Notes that Follow Along with Android App Demo Buildout - BuyCheapThings
Code for this app can be found on [Code401-Java-d6 Repo](https://github.com/codefellows/seattle-java-401d6/tree/master/class-28)
### Create a class. 
In this case, it's called BuyableItem. Someday soon, this item would be something that ends up in a database.

In Main Activity, instead of setting the text to be whatever is typed in, or static, let's set the text of the thing to be our buyable items. 

Note that inside of onCreate method on Main Activity, there is now a list of buyable items. 

A re-usable piece of UI is needed when we want to add in a piece of data -- Android also uses [fragments](https://developer.android.com/guide/components/fragments)!
* In our case, we can create a fragment to represent a single buyable item

### Make a fragment
Click new, go to Fragment, go to Fragment(Blank). Let's call it BuyableItemFragment, and make sure it creates a layout XML. It's okay to have everything checked - it will populate the file with code. 

See [Design Patterns Notes](https://github.com/SharinaS/java-fundamentals/wiki/Design-Patterns)

You'll see that there are some complicated stuff in here.

Check out the line that says that it will grab the layout and then inflate that (takes the xml file and turns it into real things on the page.

```
return inflater.inflate(R.layout.fragment_buyable...
```
Fragments want to communicate with the activity they are part of. We need to set up the hosting page to interact with that fragment. For now, comment out the `throw new RunttimeException(context.toString() + " must implement OnFragmentInteractionListener"` so we can simply see the fragment on our desired page without an error.

### Go to layout for that fragment - fragment_buyable_item.xml
It's initially very plain. Can put a textView on it with an id of title, in this case. Add a second text view, with its own id of price.
See Text for file - can change to <Constraint Layout...> which you can now see in the Component Tree to the left of the view. 

 ... and set height, like 50db for layout_height and match_content for layout_width (wrap_content only lets the future row take up minimal room, versus the entire space), and background color, like blue. See fragment_buyable_item.xml code. 

### In Main Activity, let's put the fragment where you want it. 
Drag and drop the fragment from Palette onto page. Add in constraints.

# Recylable Views
## About:
We create an adapter, which is a class we write. It implements an interface to tell Recycler View what to do. Whenever the recycler view is trying to figure out how something should look, it asks the adapter. The adapter then returns the information to recycler View. The adapter knows what should be displayed at any given moment because it references a Java wrapper, called a View Holder, which wraps around a fragment. We create the fragment, which is an xml file. 

The fragments are what actually appear in the recycler, so each row the user sees, is a fragment. 

So, the key players are: recycler view, adapter, view holder, fragment. 

## Actionable Steps
### Go to page you want the recycler view
1. Drag in from the palette: RecyclerVIew. 
2. Give it attributes - id
3. For class example, remember to set visitbility to invisible, if upon button push you want to see something on the page. 
4. Can reset background in Common Attributes to a hex code so we can see that something is actually showing up with a colored background. 
### Go to Dependencies for app
Add dependency needed for RecyclerView (see class example)
### Go to MainActivity, given class example
* Go grab the recycler view so we can render the buyable items to the screen
```
RecyclerView recyclerView = findViewById...
```
* Set Layout
```
recyclerView.setLayout...
```
* Set Adapter - this creates a BuyableItemAdapter. This opens up a new java file called BuyableItemAdapter.java
 
### Go to [BuyableItemAdapter.java](https://github.com/codefellows/seattle-java-401d6/tree/master/class-28)
Use option-enter (mac) to import stuff. 

We need to create a brand new row, from scratch, for holding data. We also need to update a row that has the correct data for a particular location.

## We want to click on a row of the Recycler as a user, and 
See the code on BuyableItemAdapter.java that lets the adapter can communicate with any Activity it's a part of that implements the following interface
```
public void onBuyableItemSelected(BuyableItem item);
```
In MainActivity, we implement the above interface:
```
public void onBuyableItemSelected(BuyableItem item) {
  Intent goToBuyActivityIntent = ...
  etc
```

Back in BuyableItemAdapter.java, we go back to the portion of code where we create a brand new row for holding data, and we add in:
```
v.setOnClickListener(new View.OnClickListener() {
  etc
```

We also need to add to the instance variables up on top. 

### Note - check MainActivity
... for code that determines where the user goes once the item is clicked on. 

# Error messages in Android
Down at the bottom of the screen, Run, usually has good information when the app crashes.

