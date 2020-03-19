# Amplify Setup for Android

For setting up amplify, see my notes [here](https://github.com/SharinaS/java-fundamentals/wiki/Android-AWS-Amplify-and-Android)

These are steps on how to add a GraphQL API to the app and automatically provision a database (DynamoDB). 
* API - something that will store data for us and something that we can access data with. 

## Add API
* This is [Step 3](https://aws-amplify.github.io/docs/sdk/android/start) of Getting Started Android SDK docs
* In terminal at root level of project, `amplify add api`.
  * for services to choose, pick `GraphQL`
  * for API name, choose default
  * For deault authorization type, choose API key
  * for description of the API key, write something like, "connecting to <API_name> API"
  * for number of days till API key expires, choose default... which is a week. Amplify will do the work for you to get a new API key. The App will reauthenticate with the database when you have a new API key. 
  * for configuring advanced setting for the GraphQL, choose default of no
  * for whether you have a annotated GraphQL schema, you probably don't (or do you?), so choose no.
  * for whether you want a guided schema creation, yes!
  * for what best described the project, choose the option of what you are building right now; you can always change it as your project gets more complex. 
  * for if you want to edit the schema now, yes you do. VS code will open (if you chose that as your favorite editor). 

### Schema
* Exclamaition point means the field is required. It's really hard to make something less required later, so be certain what you want required....
* More schema info can be found in the Android SDK docs under [GraphQL Transform](https://aws-amplify.github.io/docs/cli-toolchain/graphql?sdk=js)
```
type <API_name> @model {
  id: ID!
  exists: Boolean
  level: Int
  name: String
}
```
You'll see a warning that "The following types do not have '@auth' enabled... don't worry about it for now, as long as there is no -ToDo.

Once done, save and close VS Code. 

By the way, **Schema lives** (go to Project, versus Android) in `amplify` > `backend` > `api` > `app-name` > `schema.graphql` 

### Now to create the API
To check that there's stuff to be pushed:
```
amplify status
```
then build all the local backend resources and provision them into the cloud:
```
amplify push
```
It will ask you questions:
* You'll be asked if you want to generate code for your new API, so hit Yes.
* You'll be asked the file name pattern of graphql queries, etc, and will be given a default file path. Choose it. 
* For if you want to generate/update GraphQL operations, hit Yes. 
* For maximum statement depth regarding nesting, you might want to just choose the default of 2, unless you have good reason otherwise. 

It will then update resources in the cloud. It will create AppSync resources for you and DynamoDB stuff for you. 
* Amplify is a blessing and a curse - you don't have to interact with all the services, but it might be scary you don't have control over what it's doing. 

## View the DB Data in RecyclerView
[Go to my Wiki on Recycler View](https://github.com/SharinaS/java-fundamentals/wiki/Android-Recycler-View) to set up pulling data from the database to display in the recycler view.

# Resources
* [Java-401d9 lecture on Feb 19](https://frontrowviews.com/Home/Event/Play/5e1929feeee6d91a1854408c) from about 4:20pm onward (see lower right hand side of recorded screen).  
* [Android SDK docs](https://aws-amplify.github.io/docs/sdk/android/start) on Adding API and Database - scroll down to Step 3 and onward
* [Running a Query](https://aws-amplify.github.io/docs/sdk/android/api), or getting the data from the database - go to API > GraphQL: Realtime and Offline > Run a Query
* [Review lecture with Java-401d9](https://frontrowviews.com/Home/Event/Play/5e1929feeee6d91a185440c8) cohort at Code Fellows on Feb 26, 2020, during which Michelle builds an Android from scratch, adds Amplify and API/dynamo, queries the db.
  * Adding data to the DB occurs between about 3:45pm - 4pm, and includes some nice logic with a double roundtrip to the DB.