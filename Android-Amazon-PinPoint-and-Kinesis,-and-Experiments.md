Pinpoint has analytic-things built in. 

Note that endpoints refers to notifications.

Pinpoint provides metrics; we just need to write the code to allow it to make sure the the metrics.

Analytics is not usually something that a developer is excited to add into the app, but it's helpful for a data-driven company.

onDestroy() is an important aspect of writing metrics. It allows the app to share stuff "with its dying breath" as the activity ends. 

## Launching to Various User Groups, aka Experiments
Within app code - the APK file - you have two versions of code. There's the main-activity.xml and the main-activity_green_button.xml. Two versions, essentially within the APK. Then, the APK gets installed in 5 phones. When hte app starts up on each phone, the app checks with the server to know which xml to use. If 33% of green button one is to be launched, it gives 1/3 of users the green button one. The server also keeps track of which phone is using which file, so the button doesn't flip between colors, haha!

Can download an app ahead of time, until a certain date. 

Often there are hundreds or thousands of experiments that you may be opted into at any given time, on any one app you're on. The server sends back a boolean for any one of these 

You can also hide features that you're working on, so using an experiment allows you the developer to see the code you're working on regarding the feature, then launch that feature to 1% of users and see how folks respond to that feature. 

# Resources
[Android Docs on Kinesis and PinPoint](https://aws-amplify.github.io/docs/android/analytics)

[Remote Config Templates and Versioning](https://firebase.google.com/docs/remote-config/templates)

