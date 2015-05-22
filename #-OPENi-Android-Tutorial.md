# OPENi Android Tutorial

1. Create a client.
2. Create types.
3. Set client permissions
3. Create android application.
4. Import OPENi Android SDK.
5. Set Android Permissions

### Client Creation

Creating a client on the OPENi Platform can be dome via the [Admin dahsboard](https://demo2.openi-ict.eu/admin/login) using the Register Client tab.

![Admin Dashboard: Register Client](http://i.imgur.com/vguzjEQ.png)

Upon Client registration the "My Apps" page will appear.

![Admin Dashboard: My Apps](http://i.imgur.com/yv54yFi.png)

Client on **Manage App Permissions** and record the *api_key* and *secret*

---

### Creating Type

Types are required to store and access data within the OPENi platform. Types can be created from the admin dashboard in the "Build OPENi Types Tab"

![Admin Dashboard: Build OPENi Types](http://i.imgur.com/AxmEHj6.png)

Create the types that will be used within the application. Before the type can be used the correct permissions must be set for application to allow access to the types.

---

### Permissions

Please see the existing tutorial for Permission building: https://github.com/OPENi-ict/documentation/wiki/Permission-Builder

---

This tutorial will cover the use of the OPENi Android client library available for [download](https://demo2.openi-ict.eu/android-sdk/openi-client-lib.aar).

Create a new android project. This project will be used for the purpose of this tutorial.

Download the OPENi Android Client Library and place it into the **libs** folder within your Android project directory.

To enable your android project to utilize the library it must be imported by the porject. This is done in the **gradle.build** file.

After including the openi_SDK and making the required changes to the **gradle.build** file, it should look similar to the following:

```
apply plugin: 'com.android.application'

android {
    compileSdkVersion 21
    buildToolsVersion "21.1.2"

    defaultConfig {
        applicationId "eu.openi_ict.openiandroidcrud"
        minSdkVersion 19
        targetSdkVersion 21
        versionCode 1
        versionName "1.0"
    }
    buildTypes {
        release {
            minifyEnabled false
            proguardFiles getDefaultProguardFile('proguard-android.txt'), 'proguard-rules.pro'
        }
    }
    packagingOptions {
        exclude 'META-INF/DEPENDENCIES'
        exclude 'META-INF/DEPENDENCIES.txt'
        exclude 'META-INF/NOTICE'
        exclude 'META-INF/NOTICE.txt'
        exclude 'META-INF/LICENSE'
        exclude 'META-INF/LICENSE.txt'
        exclude 'LICENSE.txt'
        exclude 'LICENSE '
    }
}

repositories {
    flatDir {
        dirs 'libs'
    }
}

dependencies {
    compile fileTree(dir: 'libs', include: ['*.jar'])
    compile(name:'openi-client-lib', ext:'aar')
    compile 'com.android.support:appcompat-v7:21.0.3'
}
```
---

## Activity Implementation
Using the default blank activity in the android project we will

We add the call, OPENiAsync.initOPENiAsync([api_key], [secret], [application context]); to the onResume function. 
```
@Override
   protected void onResume() {
      super.onResume();
      OPENiAsync.initOPENiAsync([api_key], [secret], [application context]);
   }
```
This function takes the api_key and secret key for the application that has been setup on the OPENi Platform. 

This function will present the user with the OPENi authentication dialogs when a user starts the application and attempts to access OPENi.

---

## Examples

CRUD Examples for the OPENi System can be found on the [OPENiAndroidCRUD Application](https://demo2.openi-ict.eu/android-sdk/OPENiAndroidCRUD.zip)

The following is an example of creating an object using the Android OPENi SDK.

```
//Creating an Object
OPENiAsync.instance(MainActivity.this).createCloudletObj(oo, new ICreateCloudletObjectResult() {

    @Override
    public void onSuccess(ObjectResponse objectResponse) {
        // Do something with objectResponse
    }
    @Override
    public void onPermissionDenied() {
        // If user cancels auth dialogs. Do something here
    }
    @Override
    public void onFailure(String s) {
        // If server returns error. Do something here.
    }
});
```

---

## Permissions

Add permissions to the **AndroidManifest.xml**

**N.B.** This is needed to allow calls to the OPENi Platform

```
<?xml version="1.0" encoding="utf-8"?>
<manifest>
    ...
    <uses-permission android:name="android.permission.INTERNET" />
</manifest>

```
---




