### Setting up a Firebase project
* log into firebase with your google account
* click **"Go to console"**
* click **"Add project"** and fill out the form that comes up, make sure to select your region.
* done

The created project is now going to be visible in your console under **Recent projects**.

### Adding Firebase to your Android app
Inside the page which displays your project (I'll call it project panel), click on the Android logo icon below where it says **"Get started by adding Firebase to your app"**. The process lasts four steps.

* Register your app. First, specify the package name, which is generally the **applicationID** in your app level **build.gradle** file. Find it by going to **build.gradle (Module: app)** inside **Gradle Scripts** in your android studio project and search for the string assigned to **applicationId**. Then, add an optional nickname. Also add an SHA-1 signing certificate: On the far righter edge of Android Studio, click on the upright standing Gradle text (it is written at the outermost edge of Android studio). This opens up Gradle projects panel. If you don't see any, then click the double blue arrows to refresh it. Having your project displayed, navigate the **ROOT** folder under **Tasks --> Android** and double click **signingReport**. In the Run console of Android Studio, this generates an SHA1 signing certificate, among other things. Copy and paste it.
* Download the **google-services.json** config file and drag it inside the **app** folder. I've put mine inside `F:\Android_Development\Multiverse\app`
* Add Firebase SDK to your project by following the instructions provided in the tutorial. The tutorial provided me with this line `implementation 'com.google.android.gms:play-services-maps:16.0.0'`, which should be implemented inside app level build.gradle file as a dependency. This dependency, however, caused the gradle build to produce an error, so I switched to version 15, which resolved the error: `implementation 'com.google.android.gms:play-services-maps:15.0.0'`
* Run yout app to verify installation.

Now, so that you will be able to use firebase, you'll have to add several other dependencies (note: add them inside app-level build.gradle file, ie `build.gradle (Module:app)`, using `implementation 'PATHGOESHERE'`):
* add the **firebase core**, if not yet added: `implementation 'com.google.firebase:firebase-core:16.0.1'`
* add **firebase cloud functions**: `implementation 'com.google.firebase:firebase-functions:16.0.1'`
* add **firebase database**: `implementation 'com.google.firebase:firebase-database:16.0.1'`
* add **crashlytics**, which will allow you to recieve crash reports from users: `implementation 'com.crashlytics.sdk.android:crashlytics:2.9.7'`
* add **authentication** library: `implementation 'com.google.firebase:firebase-auth:16.0.1'`
* add **firebase client functionality**. Note that this step is obligatory. Otherwise, you won't be able to access the Firebase class, which is essential for connecting to your firebase server/database: `implementation 'com.firebase:firebase-client-android:2.3.1'`. Prior to Android Studio 2.2, this could just be taken care of by going under **File-->Project Structure** and enabling Cloud functions. But since this feature was removed, you have to declare this dependency manually.

All of the latest firebase dependencies can be seen [here](https://firebase.google.com/docs/android/setup).

Also, since you will be connecting to a database, make sure to request internet access in the manifest file, by adding `<uses-permission android:name="android.permission.INTERNET"/>` right under the manifest node

### What is firebase?
The video [here](https://firebase.google.com/docs/database/?gclid=CjwKCAiAmO3gBRBBEiwA8d0Q4oKBUnUjx1_Zxnyzhzt_C31r73o5SmPHHpgF2yYmG_uZ0QB1ZQ_2XRoCpSgQAvD_BwE) provides a very nice explanation about FRTD, but just in case you prefer reading, here's a transcript:

The Firebase realtime database (FRD) lets you **store and sync data between users** in realtime. This makes it easy for your users to **access data from any device**, web or mobile, and it makes it easy for users to **collaborate** with one another in realtime. Whenever you update data in FRD, it stores the data in the cloud and simultaneously notifies all interested devices. FRD is also optimized for **offline use**. Whenever a user loses their connection, the database SDK uses a local cache on the device to store changes. This means that when the user comes back online, their local data is automatically synchronized. Use a flexible, expression-based rules language called **Firebase Realtime Database Security Rules** (**FDSR**) to specify who has access to what pieces of data and how your database should be structured.

The Realtime Database is a **NoSQL** database and as such has different optimizations and functionality compared to a relational database. The Realtime Database API is designed to only allow operations that can be executed quickly. This enables you to build a great realtime experience that **can serve millions of users without compromising on responsiveness**. Because of this, it is important to think about how users need to access your data and then structure it accordingly. Read about how to strcuture your FRD [here](https://firebase.google.com/docs/database/web/structure-data).

### Writing data to and reading data from Firebase Realtime Database
The two main classes of interes for performing write and read operations are [FirebaseDatabase](https://firebase.google.com/docs/reference/android/com/google/firebase/database/FirebaseDatabase) and [DatabaseReference](https://firebase.google.com/docs/reference/android/com/google/firebase/database/DatabaseReference).
* **FirebaseDatabase** is the entry point for accessing your database. You can get the default/root database instance which is paired to your android project by calling `Firebase.getInstance()`. Then, to get a specific location of your database (this information will be returned as DatabaseReference), call the `getReference(String path)` method.
* **DatabaseReference** represents a particular location in your database. This class is the basis for all database operations (reading, writing, ...).

Write data to the database:
* (1): Query a FirebaseDatabase instance: `FirebaseDatabase fd = FirebaseDatabase.getInstance()`
* (2): Determine the location to which you want to write by creating a DatabaseReference from the previously created FirebaseDatabase instance: `DatabaseReference messages = fd.getReference("messages");`. If you visualise your database as a tree, this creates a subdirectory called _messages_ under the root database directory. If you were to specify _messages/m1/test1_ as the reference string, for example, three subdirectories would be created (messages --> m1 --> test1).
* (3): Set a value to the DatabaseReference: `messages.setValue("Hello World!");`

Voila! You've written data to your database!

To read data from the database, you have to add a ValueEventListener to the DatabaseReference to which you write data to. This listener contains two methods, onDataChange and onCancelled. The onDataChange method is called each time the data at the specified database location is changed:
```java
       messages.addValueEventListener(new ValueEventListener() {
            //this method gets called every time data is changed
            @Override
            public void onDataChange(@NonNull DataSnapshot dataSnapshot) {
                String value = dataSnapshot.getValue(String.class);
                Log.d(TAG, "Value is: " + value);
            }

            @Override
            public void onCancelled(@NonNull DatabaseError databaseError) {
                Log.w(TAG, "Failed to read value.", error.toException());
            }  
        });
```
The **addValueEventListener(ValueEventListener listener)** adds a listener for changes in the data at the location of the _DatabaseReference_. Each time the data changes, this listener will be called with an immutable snapshot of the data (the `onDataChange` method will fire up).

A **DataSnapshot** instance (api [here](https://www.firebase.com/docs/java-api/javadoc/com/firebase/client/DataSnapshot.html)) contains a copy of data from a Firebase location. Any time you read data from your database, you receive it as a _DataSnapshot_. They are passed to various listeners, such as _ValueEvenetListener_ or _ChildEventListener_. They are immutable (can't be changed and will never change).

Above, the method getValue(Class<T> valueType) has been used, which forces the data contained in that snapshot to be converted into the class of your choosing, for example a String: `String value = dataSnapshot.getValue(String.class);`
 