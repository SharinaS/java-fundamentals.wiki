Demo Code can be found [here](https://github.com/codefellows/seattle-java-401d6/tree/master/class-28), which notes are based on.

### Create a class. 
In this case, it's called BuyableItem. Someday soon, this item would be something that ends up in a database.

In Main Activity, instead of setting the text to be whatever is typed in, or static, let's set the text of the thing to be our buyable items. 

Note that inside of onCreate method on Main Activity, there is now a list of buyable items. 

A reusible piece of UI is needed when we want to add in a piece of data -- Android also uses [fragments](https://developer.android.com/guide/components/fragments)!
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
See Text for file - can change to <LinearLayout...> which you can now see in the Component Tree to the left of the view. 

### In Main Activity, let's put the fragment where you want it. 
Drag and drop the fragment from Palette onto page. Add in constraints.

# Recylable Views
## About:
We create an adapter, which is a class we write. It implements an interface to tell Recycler View what to do. Whenever the recycler view is trying to figure out how something should look, it asks the adapter. The adapter then returns the information to recycler View. The adapter knows what should be displayed at any given moment because it references a Java wrapper, called a View Holder, which wraps around a fragment. We create the fragment, which is an xml file. 

The fragments are what actually appear in the recycler, so each row the user sees, is a fragment. 

So, the key players are: recycler view, adapter, view holder, fragment. 

## Actionable Steps
### Go to page you wan the recycler view
1. Drag in from the palette: RecyclerVIew. 
2. Give it attributes - id, and set wrap_content for layout_height and match_content for layout_width (wrap_content only lets the future row take up minimal room, versus the entire space).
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
 
### Go to BuyableItemAdapter.java
Use option-enter (mac) to import stuff. 

We need to create a brand new row, from scratch, for holding data. We also need to update a row that has the correct data for a particular location.

***To create a brand new row***
```
public static class BuyableItemViewHolder extends RecyclerView.ViewHolder {
```
Do alt-enter for this above code as needed. 

The above code holds onto the view data that you need. So... add in info about item title and item price:
```
TextView itemTitleView;
TextView itemPriceView;
```

Then, drop down a few lines to add in View information and LayoutInflater
```
View v = LayoutInflater.from(parent.getContext())
```

You'll need to add in, a few lines up, more information about title and price:
```
this.itemTitleView = itemView.findViewById(R.id.title);
etc
```

Make sure to 

Down below, you'll need to add information about the row that needs to be updated for a particular location/index:
```
public void onBindViewHolder(@NonNull BuyableItemViewHolder holder, int position) {
```



