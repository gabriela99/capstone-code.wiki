
## About
This project was completed for Elias Khattar’s capstone project, wherein a mobile app was to be created. This goal for this app was to connect colleagues within an organization by means of searching for colleagues with specific skills and by providing the user with the ability to see the contact information of said colleagues. 

## Tools
* Programming language: Java
  * Language could have been Java, Kotlin, or Flutter
  * Java was selected due to an online course I had taken over the summer + guidance from a professor with Java knowledge
* IDE: Android Studio https://developer.android.com/studio/
  * This was selected due to the project having to be an android app
* Build tool: Gradle
  * Build tool could have been Gradle or Maven
  * Gradle is preferred over Maven by Google 
  * Gradle is much faster, which made a huge difference while developing and testing the UI with an emulator
* Database: Firebase Realtime Database 
  * Firebase was selected due to time constraints

## Architecture

![Reto architecture](https://raw.githubusercontent.com/gabriela99/capstone-code/master/documentation/Screenshot%202019-11-22%20at%2009.39.31.png)

## Database
### Firebase

This Android app follows the MVVM pattern and has a Firebase Realtime Database to handle the user information.  

Within the Firebase Realtime Database, there is the “Users” collection where the User UID’s can be found, and within it there are fields for each users “name”, “role”, and “skills”. 

Firebase is also used for authentication due to time restrictions and simplicity. An email and password registration is utilized, where they also provide their name. The users password and email is then verified, and stored within Firebase. Accessibility to the users password is not provided so there is no need for hashing in this case. 

## Android

As for the Android application, I followed an MVVM (Model, View, ViewModel) approach and programmed the app with Java. The subsequent sections can all be found within the directory `java/com.example.capstone_code (main)`. Further explanations of the methods used within each class can be found in the javadoc comments above each method.

### Firebase Helper

In order to gain access to Firebase’s Realtime Database, a file within `utils` called `FirebaseDatabaseHelper.java` instantiates the connection with:

```   
 public FirebaseDatabaseHelper() {
        mDatabase = FirebaseDatabase.getInstance();
        mReferenceUsers = mDatabase.getReference("Users");
    }
```
From thereon, there is a method called `readUsers`, which loops through the current `DataSnapshot` and adds the users to a List of type `User`, which we can find in the Model.

### Model

The Model holds the variables, as well as a constructor, getters, and setters for the `User` model. Just as it is in the database, the variables are simply  “name”, “role”, and “skills”. 

### ViewModel

The ViewModel is the major part of this Android app. To explain it, I will follow the Lifecycle of the app. To begin, `LoginActivity.java` is launched. This occurs due to the `<intent-filter>` being placed within LoginActivity’s section in `AndroidManifest.xml`. 

ProfileActivity.java

ColleagueProfileActivity.java

RegisterActivity.java

SettingsActivity.java 

UserListActivity.java 

Last, but also least importantly, there is `SensorActivity.java`. This Activity is rather unrelated to the rest of the app. It is mainly to capture and display information from the builtin accelerometer, and is done purely for the Mobile Dev module. 

### View

The `view` directory is composed of `UsersAdapter.java` and `UserItemView.java`. 

However, the View of the MVVM structure for this project mainly exists as XML files which I will discuss in the following section.

### XML

This section, unlike the Java components of this app, can be found within the `res` directory. This holds `drawable` and `mipmap` which both hold images and backgrounds. Then there is `menu`, a folder dedicated to the menu options within the toolbar. `values` contains colours, strings, and styles. And most importantly, `layout` holds the XML files that correspond to the Activities found in the ViewModel. The corresponding files can be recognized by the following style: if the Activity is `LoginActivity.java`, then the corresponding file is `activity_login.xml`. The two exceptions being `toolbar.xml` and `user_list_item.xml`. `toolbar.xml` is, unsurprisingly, the toolbar layout, and `user_list_item.xml` is the formatting for each item within the `activity_user_list.xml` recycler view. Meaning, for the users in the user list, they each have the format that `user_list_item.xml` displays. 




