Allows you to write concise and reliable tests. See the [Espresso](https://developer.android.com/training/testing/espresso) docs.

## Android Studio and Testing
There are two testing files - AndroidTest runs on a phone or emulated phone. The file test is a standard Java test. 

## Has Good documentation
Check out the [setup instructions](https://developer.android.com/training/testing/espresso/setup), but much of the Android Studio setup dependencies may already be setup to make life easier, so you often can just skip the setup. This setup does touch upon JUnit4 test using Rules too. 

## Steps
* See [Class-27, Oct 22 2019 from Code401Javad6](https://github.com/codefellows/seattle-java-401d6/tree/master/class-27/BuyCheapStuff/app/src/androidTest/java/com/ferreirae/buycheapstuff), specifically file: MainActivityEspressoTest.java
* Check that ExampleInstrumentedTest passes within androidTest > java
* Add rules dependency from [setup](https://developer.android.com/training/testing/espresso/setup)
* Create a new MainActivityEspressoTest
* Copy a few tests from the [Espresso Docs Setup page](https://developer.android.com/training/testing/espresso/setup)

## Record Your Espresso Test
Go to Run up on top, and cick Record Your Espresso Test
* You then (slowly) do a few actions (ie, add in a username, hit save). 
* You can't fully trust it, so check over the code, especially regarding how it grabs a view.
* It will output a bunch of code that is for testing!

## What to Test
* Super basic tests: stuff is displayed
* interaction: actually type stuff, press buttons, expect results. 
  * Can test if it gives an expected error message.
  * Buttons I want to press are off the page (scrolled off the page or keyboard covering them)
  * Useful for error handling for weird user input

It's okay to use the Run > Record Espresso Test, but you'll need to read through the errors and remove or change stuff to make it run.

Remember to run tests on different types of computers - tablet versus phone, etc.