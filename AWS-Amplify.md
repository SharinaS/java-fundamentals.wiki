**MAKE SURE: Amplify docs used are for version 2.0**

Download needed:
Instructions for download are in the [docs](https://aws-amplify.github.io/docs/)
```
$ npm install -g @aws-amplify/cli
$ amplify configure
```

GraphQL - graph query language
You send posts requests; inside the body, you tell graphql what you'd like from the backend. It then handles what needs to be pulled from the database. 

# Steps
[AWS Amplify docs for Android](https://aws-amplify.github.io/docs/android/start)
## Go to app Gradle 
* to add a class path
* dependencies
* plugin

Sync gradle and rebuild the project

## Go to Terminal to the app (buy cheap stuff)
```
amplify init
```

Use Visual Studio Code, as it will open faster than IntelligJ
Chose the type of app - android
where is your res directory - type in file path (ie, app/src/main/res)
Use default provider 
