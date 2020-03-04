# Amplify
A framework for mobile devs to do stuff with AWS. It's a client framework, so it works on the client side of your app.

Note that version 2.0 of the Android Amplify docs is what you want to use, as of Feb 2020. 

Currently Amplify is in preview mode and not intended for production use... as of Feb 2020. So, don't use it in production apps for big business (real life). Can still use in projects. Will have to do all the manual work to pull all the services together if not using amplify. 

Amplify makes setting up permissions a much easier process. Otherwise, you have to generate API keys manually and set up permissions much more manually. 

## Make it Happen
### Step 0: Signup
* Sign up for AWS account
* [Install](https://aws-amplify.github.io/docs/) the CLI... which means you need Node.js b/c it uses Node.
  * Check if you have amplify with this command: `which amplify`

Head over to the "Getting Started Page" for Android Apps - [Getting Started](https://aws-amplify.github.io/docs/sdk/android/start)

### Step 1: Configure your App
* Cut and paste code as directed from [start guide](https://aws-amplify.github.io/docs/sdk/android/start)
  * Classpath - to `build.gradle(Project: ___ )`
  * Dependencies - to `build.gradle(Module: app)`
  * add code to the Manifest file - MqttService stuff and uses-permissions stuff.

Note - if you start getting weird error messages later in development, about anything onvolving Mqtt, make sure you added your permissions and user service appropriately.

Finish by running (building) your project and making sure it still works.

### Step 2: Project Initialization
* Run `amplify init` in the terminal, within project.
  * for name - it will autofill
  * for environment - use project name with env tacked onto the end
  * for default editor - choose VS Code. 
  * for type of app - choose android
  * for Res directory - choose default (`app/src/main/res`)
  * for using an AWS profile - hit Yes. If you don't have one, it will walk you through how to create one. 
  * for choosing the profile you want to use - choose default

* It'll initialize the project in the cloud...

There are 3 services AWS will use to initialize project in the cloud:
* S3 
* IAM (identify and access management)
* Cloud Formation - automates all deployments of S3 and IAM you are using.

Commands to make use of: 
* `amplify status` - to see if stuff added is locally configured or deployed
* `amplify <category> add` - To add features like user login or a backend API
* `amplify push` - to build all local backend resources and provision into the cloud
* `amplify publish` - to build all local backend and frontend resources (if you have hosting category added)

### Check AWS Console
Head over to your AWS and check your Amazon S3 buckets - you should see your project has a bucket now - and IAM.

### For Step 3 and Adding a Database, see my notes on that
... in my wiki [here](https://github.com/SharinaS/java-fundamentals/wiki/Android-AWS-Amplify-and-Database-Setup-with-GraphQL-API)

# Resources
* [FrontRow for 401d9 cohort and Amplify and DynamoDB](https://frontrowviews.com/Home/Event/Play/5e1929feeee6d91a1854408c) on Feb 19, 2020. 
* [Pokemon demo project from 401d9](https://github.com/codefellows/seattle-java-401d9/tree/master/class-26/pokemon)
* [Getting started with Amplify](https://aws-amplify.github.io/docs/sdk/android/start)