# DOCUMENTATION

### Name   - GoogleLoginApi (V-1.0)
### Author - Sagar kumar Nayak
### Date   - 8 aug 2016

***

## Introduction
The google Login integration can be used for validation in any apps we want. this is an easy way to verify a authenticated user. we can easily do a google login integration in our apps, but this lib can make the work more easy. we dont have to do the usual code writing for the integration and parsing the values out of result. you can just use the functions defined and get the values from google with few lines.

## Requirement

* A compatible Android device that runs Android 2.3 or newer and includes the Google Play Store or an emulator with an AVD that runs the Google APIs platform based on Android 4.2.2 or newer and has Google Play Services version 9.2.1 or newer.
* The latest version of the Android SDK, including the SDK Tools component. The SDK is available from the Android SDK Manager in Android Studio.
* A project configured to compile against Android 2.3 (Gingerbread) or newer.

## How To Use
1.  create a google developer account if you don't have one. and then create a new project.
2.  get a google Configuration file for your project. and download it. you can get it from [here](https://developers.google.com/mobile/add?platform=android&cntapi=signin&cnturl=https:%2F%2Fdevelopers.google.com%2Fidentity%2Fsign-in%2Fandroid%2Fsign-in%3Fconfigured%3Dtrue&cntlbl=Continue%20Adding%20Sign-In).
3.  add the google configuration json file to your android app directory.
4.  add dependency to your project level gradle
          `````classpath 'com.google.gms:google-services:3.0.0'`````
5.  add dependency to your app level gradle `````
    compile 'com.google.android.gms:play-services-auth:9.2.1'````` and include plugin at the end `````apply plugin: 'com.google.gms.google-services'`````
6.  create a class Libclass.class and paste the code from [Libclass.class](https://github.com/sagarnayak/GoogleLogin/blob/master/app/src/main/java/com/csm/library/googlelogin/Libclass.java) to your package along side the activity you are going to use the google login.
7.  create a layout resource file named googlelogin.xml in layouts and paste code from [googlelogin.xml](https://github.com/sagarnayak/GoogleLogin/blob/master/app/src/main/res/layout/googlelogin.xml) into the same package.
8.  add this element to your activity layout as required to show the login button. you can place this as per your requirement.

        <com.csm.library.googlelogin.Libclass
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:id="@+id/libclass"
        android:layout_centerHorizontal="true"
        android:layout_centerVertical="true" />

9.  get a reference for the element in the java code.

        Libclass libclass;
        libclass = (Libclass) findViewById(R.id.libclass);

10. On you activity `````onActivityResult()````` write this code.

        if (requestCode == Libclass.GOOGLE_SIGNIN_RESULT_CODE) {
            GoogleSignInResult result = Auth.GoogleSignInApi.getSignInResultFromIntent(data);
            libclass.setGoogleSignInResult(result);
        }

11. and you are done

## Functions

### setGoogleSignInResult(GoogleSignInResult googleSigninResult)

To set the result we got in a successful login to the Libclass for parsing. this is called in onActivityResult() of the activity.

### isGoogleSignInResultPresent()

To check if the google sign in result has any values in it or not. if we have a successful login then this will return true, else it will return false.

### getresult()

To get the result we got in a successful login froom google api. this values will be in a arraylist set as key values pair inside a Hashmap.

### logout()

To logout from the logged in google account.


## Refrence

[Google Sign in for Android](https://developers.google.com/identity/sign-in/android/)