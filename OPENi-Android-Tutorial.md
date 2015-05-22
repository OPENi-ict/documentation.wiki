# OPENi Android Tutorial

1. Create a client.
2. Create types.
3. Set client permissions
3. Create android application and import OPENi SDK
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
### Android Application

The OPENi Android client library available for [download here](https://demo2.openi-ict.eu/android-sdk/openi-client-lib.aar).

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

##### Activity Implementation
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

##### Examples

CRUD Examples for the OPENi System can be found on the [OPENiAndroidCRUD Application](https://demo2.openi-ict.eu/android-sdk/OPENiAndroidCRUD.zip)

The following is an example of creating an object using the Android OPENi SDK.

```
//Creating an Object using OPENiObject
private void createCloudletObject() {

   OPENiObject obj = new OPENiObject();
   obj.setOpeniType("t_55498fbeed28c6a26946af8643e2743d-167");
   final Map data = new HashMap();
   ArrayList<String> strings = new ArrayList<String>();
   strings.add("Create Object");


   OPENiAsync.instance(MainActivity.this).createCloudletObj(obj, new ICreateCloudletObjectResult() {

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
}
```

```
//Creating an Object using JSON Object
private void createCloudletObject() {

   String typeId = "t_55498fbeed28c6a26946af8643e2743d-167";
   JSONObject jo = new JSONObject();
   ArrayList<String> strings = new ArrayList<String>();
   strings.add("Create using JSON");

   OPENiAsync.instance(this).createCloudletObj(typeId, jo, new ICreateCloudletObjectResult() {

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
}
```

```
//Reading an Object
private void readCloudletObject() {
   
   OPENiAsync.instance(OPENiAndroidCrud.getAppContext()).getCloudletObject("[objectID]", new ICloudletObjectResponse() {

      @Override
      public void onSuccess(OPENiObject openiObject) {
          // Do something with openiObject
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
}
```
```
//List OPENi Object for user
private void listCloudletObjects() {
   
   OPENiAsync.instance(OPENiAndroidCrud.getAppContext()).listCloudletObjects(null, null, null, false, null, null, null, new IListObjectsResponse() {
      @Override
      public void onSuccess(OPENiObjectList openiObjectList) {
          // Do something with openiObjectList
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
}
```
```
//Update OPENi Object.
private void updateCloudletObjects() {
   OPENiAsync.instance(OPENiAndroidCrud.getAppContext()).execOpeniApiCall(new IOPENiAPiCall() {
      @Override
      public Object doProcess(String auth) {
         //Get data from other object
         Map data = obj1.getData();
         ArrayList stringArray = (ArrayList) data.get("stringArray");
         stringArray.add("Updated");
         data.put("stringArray",stringArray);
         obj1.setData(data);

         try {
            return new ObjectsApi().setObjectByAuthToken("[objectID]", obj1, auth);
         } catch (ApiException e) {
            e.printStackTrace();
            return null;
         }
      }
      @Override
      public void onSuccess(Object o) {
          // Do something with o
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
}
```
```
//Delete OPENi Object.
private void deleteCloudletObjects() {
   
   OPENiAsync.instance(OPENiAndroidCrud.getAppContext()).execOpeniApiCall(new IOPENiAPiCall() {

      @Override
      public Object doProcess(String auth) {
         try {
            return new ObjectsApi().removeObjectByAuth("[objectID]", auth);
         } catch (ApiException e) {
            e.printStackTrace();
            return null;
         }
      }
      @Override
      public void onSuccess(Object o) {
          // Do something with o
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
}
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




