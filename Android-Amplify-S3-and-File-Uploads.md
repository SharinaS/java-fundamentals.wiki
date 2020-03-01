A storage service that stores files.

Used for:
* json files
* image files

File Uploading to S3 allows you to get an image from the smart phone and upload it into the cloud to be saved in an S3 bucket. 


## Open files using storage access framework:
ACTION_OPEN_DOCUMENT
[Search for documents](https://developer.android.com/guide/topics/providers/document-provider)

Filters let you get specific so you don't open wrong things. 

Make a button
Write a method, such as the following start of one in [Buy Cheap Things]:
```
private static final int READ_REQUEST_CODE = 42;
...
/**
 * Fires an intent to spin up the "file chooser" UI and select an image.
 */
public void performFileSearch() {

    // ACTION_OPEN_DOCUMENT is the intent to choose a file via the system's file
    // browser.
    Intent intent = new Intent(Intent.ACTION_OPEN_DOCUMENT);

    // Filter to only show results that can be "opened", such as a
    // file (as opposed to a list of contacts or timezones)
    intent.addCategory(Intent.CATEGORY_OPENABLE);

    // Filter to show only images, using the image MIME data type.
    // If one wanted to search for ogg vorbis files, the type would be "audio/ogg".
    // To search for all documents available via installed storage providers,
    // it would be "*/*".
    intent.setType("image/*");

    startActivityForResult(intent, READ_REQUEST_CODE);
}
```

[Process Results](https://developer.android.com/guide/topics/providers/document-provider)
```
@Override
public void onActivityResult(int requestCode, int resultCode,
        Intent resultData) {

    // The ACTION_OPEN_DOCUMENT intent was sent with the request code
    // READ_REQUEST_CODE. If the request code seen here doesn't match, it's the
    // response to some other intent, and the code below shouldn't run at all.

    if (requestCode == READ_REQUEST_CODE && resultCode == Activity.RESULT_OK) {
        // The document selected by the user won't be returned in the intent.
        // Instead, a URI to that document will be contained in the return intent
        // provided to this method as a parameter.
        // Pull that URI using resultData.getData().
        Uri uri = null;
        if (resultData != null) {
            uri = resultData.getData();
            Log.i(TAG, "Uri: " + uri.toString());
            showImage(uri);
        }
    }
}
```

The application then gets the path on how to access that file. 

## Storage
[The doc is here](https://aws-amplify.github.io/docs/android/storage)

## Upload a file that is associated with Database
A task type associated with a particular file, for example

Make sure this stuff is in app... search doc for: "Attach the following policy to your IAM role to grant it programmatic read-write access to your bucket:" ... it's probably already setup though.

Do the Schema Setup. 
Setup Credentials?
Update the code with code, which has this in it "PutPostWithPhotoMutation addPostMutation = PutPostWithPhotoMutation.builder()
                .title(title)"

# Resources
* [Front Row of my own Code Review](https://frontrowviews.com/Home/Event/Play/5d76a971bdb9b10d0cb5ce4e) from Code401-Java-d6 on Nov 7, 2019; which shows how to use Picasso to show the image of an image on a detail page that was uploaded to the cloud from the app.
* [Docs on using Android Storage](https://aws-amplify.github.io/docs/android/storage) - mishmashed this code to make my code work, which can be seen in my [taskmaster app on GitHub](https://github.com/SharinaS/taskmaster).
* [Downloading a file from S3 Bucket](https://docs.aws.amazon.com/aws-mobile/latest/developerguide/mobile-hub-add-aws-mobile-user-data-storage.html#mobile-hub-add-aws-user-data-storage-download) 
  * Not used for taskmaster app, as Picasso was used instead
* [Picasso](https://square.github.io/picasso/)
  * Used for displaying a URL stored in S3 in taskmaster app
* [FrontRow video of lecture](https://frontrowviews.com/Home/Event/Play/5e1929feeee6d91a185440bc) of using Amplify with S3 for Android on Feb 25, 2020 with the Java-d9 401 level cohort at Code Fellows.
* [Lecture demo with 401-Javad9](https://frontrowviews.com/Home/Event/Play/5e1929feeee6d91a185440d6) on Feb 27, 2020 at Code Fellows, where Michelle demos how to use filepicker and S3 for Android demo app -- see from 2:20pm to 3pm.
  * [Demo Android app](https://github.com/mnfmnfm/Growth) called Growth, built by Michelle F to review building an Android app with Amplify.
