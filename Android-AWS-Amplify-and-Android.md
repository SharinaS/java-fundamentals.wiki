# Amplify
A framework for mobile devs to do stuff with AWS. It's a client framework, so it works on the client side of your app.

Note that version 2.0 of the Android Amplify docs is what you want to use, as of Feb 2020. 

## Make it Happen
* Sign up for AWS account
* [Install](https://aws-amplify.github.io/docs/) the CLI... which means you need Node.js b/c it uses Node.
  * Check if you have amplify with this command: `which amplify`
* Currently Amplify is in preview mode and not intended for production use... as of Feb 2020. So, don't use it in production apps for big business (real life). Can still use in projects. 

## Follow the "Getting Started Page" for Android Apps
* [Getting Started](https://aws-amplify.github.io/docs/sdk/android/start)

### Step 1: Configure your App
* Cut and paste code as directed from [start guide](https://aws-amplify.github.io/docs/sdk/android/start)
  * Classpath - to `build.gradle(Project: ___ )`
  * Dependencies - to `build.gradle(Module: app)`
  * to the Manifest file

Note - if you start getting weird error messages later in development, about anything onvolving Mqtt, make sure you added your permissions and user service appropriately.





# Resources
* [FrontRow for 401d9 cohort and Amplify and DynamoDB](https://frontrowviews.com/Home/Event/Play/5e1929feeee6d91a1854408c) on Feb 19, 2020. 
* [Pokemon demo project from 401d9](https://github.com/codefellows/seattle-java-401d9/tree/master/class-26/pokemon)
* [Getting started with Amplify](https://aws-amplify.github.io/docs/sdk/android/start)