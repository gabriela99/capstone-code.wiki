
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
  * Firebase was selected due to the project time constraint and the simplicity of the database setup

## Architecture
This Android app follows the MVVM pattern and has a Firebase Realtime Database to handle the user information.  

![Reto architecture](https://raw.githubusercontent.com/gabriela99/capstone-code/master/documentation/Screenshot%202019-11-22%20at%2009.39.31.png)

## Database
### Firebase

Within the Firebase Realtime Database, there is the “Users” collection where the User UID’s can be found, and within it there are fields for each users “name”, “role”, and “skills”. 

Firebase is also used for authentication due to time restrictions and simplicity. An email and password registration is utilized, where they also provide their name. The users password and email is then verified, and stored within Firebase. Accessibility to the users password is not provided so there is no need for hashing in this case. 

## Android

As for the Android application, I followed an MVVM (Model, View, ViewModel) approach and programmed the app with Java. It is not implemented in the recommended way as Firebase is still coupled with the Activities in some cases and to properly implement it would not be possible within the time span. The subsequent sections can all be found within the directory `main/java/com.example.capstone_code`. Further explanations of the methods used within each class can be found in the Javadoc comments above each method.

### Firebase Helper

In order to gain access to Firebase’s Realtime Database and to keep the logic separated from the presentation layer as much as possible, a file within `utils` called `FirebaseDatabaseHelper.java` instantiates the connection with:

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

The ViewModel is the major part of this Android app. It holds and prepares the data for the user interface. To explain it, I will follow the Lifecycle of the app. To begin, `LoginActivity.java` is launched. This occurs due to the `<intent-filter>` being placed within LoginActivity’s section in `AndroidManifest.xml`. 

In particular, `LoginActivity.java` checks to see if there is already a logged in user from the previous state, and if not then they can input their `email` and `password` to be redirected to the user list. 

Similarly, `RegisterActivity.java` allows users to login with their `name`, `email`, and `password` and redirects the user to the settings page in order to immediately fill in their `role` and `skills`.

`ProfileActivity.java`, which can be found in the toolbar after logging in, displays the information from the current user and a button to edit the information, which leads to `SettingsActivity.java`. `ProfileActivity.java` also includes the toolbar, which allows the user to go back a page, or, via the menu, to go to `UserListActivity.java` or to logout via Firebase, which then takes them back to `LoginActivity.java`.

As was just mentioned, the user can go to `SettingsActivity.java` from their own profile page, and they can edit their `name`, `role`, and `skills` fields. `name` should be their full name, but this is not enforced for now. `role` and `skills` both have a limited amount of options which appear as autocomplete options. The logic for this is found in the `autoCompleteText.java` file in the `utils` directory. 

In `UserListActivity.java` the user can see all organization members with created accounts. This includes their role, and is done by means of populating a recycler view with the users taken from `FirebaseDatabaseHelper.java`. The toolbar is also included within this activity, and the search function exists here. The search can be found within the `onQueryTextChange` method, and is completed by searching through the Firebase user list and returning the results that match either the name, role, or skills that the user had typed into the search field. 

From the filtered or unfiltered user list, the user can click on a colleagues profile, which takes them to the corresponding `ColleagueProfileActivity.java`. On this page, the data is once again populated by means of the users adapter and a toolbar is visible. 

Last, and also least importantly, there is `SensorActivity.java`. This Activity is rather unrelated to the rest of the app. It is mainly to capture and display information from the builtin accelerometer, and is done purely for the Mobile Development module. 

### View

The `view` directory is composed of `UserItemView.java` and `UsersAdapter.java`. Both contribute to the recycler view found in `UserListActivity.java`. 

`UserItemView.java` sets the layout of the items (each user in the user list), by taking the views from XML and binding them to the respective fields from the model by means of `.setText()` and their key.  

`UsersAdapter.java` builds upon the holder created in `UserItemView.java` by redirecting the user to the corresponding `ColleagueProfileActivity.java` page when a particular user is clicked on. This class also ensures the user list is updated after a search is completed on the user list page, and returns the amount of items exist in the recycler view in order to properly render the user list. 

However, the View of the MVVM structure for this project mainly exists as XML files which I will discuss in the following section.

### XML

This section, unlike the Java components of this app, can be found within the `res` directory. This holds `drawable` and `mipmap` which both hold images and backgrounds. Then there is `menu`, a folder dedicated to the menu options within the toolbar. `values` contains colours, strings, and styles. And most importantly, `layout` holds the XML files that correspond to the Activities found in the ViewModel. The corresponding files can be recognized by the following style: if the Activity is `LoginActivity.java`, then the corresponding file is `activity_login.xml`. The two exceptions being `toolbar.xml` and `user_list_item.xml`. `toolbar.xml` is, unsurprisingly, the toolbar layout, and `user_list_item.xml` is the formatting for each item within the `activity_user_list.xml` recycler view. Meaning, for the users in the user list, they each have the format that `user_list_item.xml` displays. 


