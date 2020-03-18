[See also my Wiki notes from Java-d6 Lecture, from October and Nov 2019](https://github.com/SharinaS/java-fundamentals/wiki/Android-Fragments,-Recycler-Views-and-Adapters).

*The following are notes created while working on [GFTastyNoms](https://github.com/SharinaS/GFTastyNoms) in March, 2020*

# Things to Know
## Recycler View
Extremely common thing to put in an Android App

## View Adapter
The View Adapter has the job of telling the Recycler View what to display at each row. 

The View Adapter needs to know these things, at each index i, to determine what that row's view should look like:
* The contents/data at each index
* The total length
* How to create a single row.

## Fragments
Like in Spring and Thymeleaf, they are for small pieces of UI that you want to reuse in various activities. In android, you can have Java files backing those bits of logic. 

# Make a Recycler View
## Add Recycler View to xml file
Drag a RecyclerView from the Palette over to the screen of the xml file you want it on. Let it add dependencies and sync, if you haven't done that manually already. 

Add constraints to the RecyclerView on all four sides of 16dps. In Attributes, give it a layout_height of `match_constraint`, which makes it as tall as it needs to be to be between whatever you'd like it to be between. 

This recycler view does nothing at this point. Next, must set up view adapter and follow the docs.

## Set up View Adapter
Open up [the Recycler View docs](https://developer.android.com/guide/topics/ui/layout/recyclerview#java)

In the project directory, next to your other classes (like Main Activity), make a new `Fragment (List)`.
* When prompted - fill in "Object Kind," (ie, GFNomsPlaces) then click `finish`.
* It will generate many files, including two classes.

## Open Up the New RecyclerViewAdapter file (that was just created)
https://frontrowviews.com/Home/Event/Play/5e1929fdeee6d91a18544045# <-------- 1:12:33 into the video.  



# Resources
## Docs and Lecture Notes
* [Android Docs on Recycler View](https://developer.android.com/guide/topics/ui/layout/recyclerview#java)
* [Android Studio Guide](https://developer.android.com/studio/intro)
* [Wiki notes from Java-d6 Lecture, from October and Nov 2019](https://github.com/SharinaS/java-fundamentals/wiki/Android-Fragments,-Recycler-Views-and-Adapters).
* [Javad9 Github repo, class 28 on Feb 12, 2020, lecture on Recycler Views](https://github.com/codefellows/seattle-java-401d9/tree/master/class-28), with [demo app repo called Pokeman here](https://github.com/codefellows/seattle-java-401d9/tree/master/class-26/pokemon)
* [FrontRow recording of Javad9 cohort's lecture on Feb 12, 2020 on Recycler Views](https://frontrowviews.com/Home/Event/Play/5e1929fdeee6d91a18544045#)

## Projects
* [Taskmaster, built in Oct-Nov 2019](https://github.com/SharinaS/taskmaster)
* [GFTastyNoms, built in Feb-March, 2020](https://github.com/SharinaS/GFTastyNoms)
* [Buy Cheap Stuff demo, built by Michelle in Oct 2019](https://github.com/codefellows/seattle-java-401d6/tree/master/class-33/BuyCheapStuff)