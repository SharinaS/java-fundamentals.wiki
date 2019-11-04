Resources:
## Docs
Good clear [docs on Android](https://aws-amplify.github.io/docs/android/authentication)
* "drop-in" UI available to create a packaged deal for user authentication

# Steps
## Install dependencies
Add dependencies to build.gradle
Update minSdkVersion to 23, found within defaultConfig

in terminal: `amplify add auth`, then `amplify status`, then amplify status`

Make sure manifest contains internet and network only stuff

## Initialization
Go to MainActivity

### Checks if user is logged in, and initializes aws mobile client:
Use this starting code, but see class example on Nov 4 to adapt it:
```
AWSMobileClient.getInstance().initialize(getApplicationContext(), new Callback<UserStateDetails>() {

        @Override
        public void onResult(UserStateDetails userStateDetails) {
            Log.i("INIT", "onResult: " + userStateDetails.getUserState());
        }

        @Override
        public void onError(Exception e) {
            Log.e("INIT", "Initialization error.", e);
        }
    }
);
```
## How to SignIn
In MainActivity view, add a signin button

Go to MainActivity and grab id for button
```
Button signinButton = findViewById(R.id.signin);
```

Create an onClickListener and check docs for signIn starting code:
* See Nov 4 class code for adaptations that may work for taskmaster
```
// 'this' refers the the current active activity
AWSMobileClient.getInstance().showSignIn(this, new Callback<UserStateDetails>() {
    @Override
    public void onResult(UserStateDetails result) {
        Log.d(TAG, "onResult: " + result.getUserState());
    }

    @Override
    public void onError(Exception e) {
        Log.e(TAG, "onError: ", e);
    }
});
```

## How to signOut
In MainActivity, add a signout button in the view to use to call the code needed.

Grab the button id and set an onClickListener in the MainActivity in create. Use starting code:
```
AWSMobileClient.getInstance().signOut();
``` 