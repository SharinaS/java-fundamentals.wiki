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
It's initially very plain. Can put a textView on it.

### In Main Activity, let's put the fragment where you want it. 
Drag and drop the fragment from Palette onto page. Add in constraints.