# Permission Builder

***

Step by Step Guide for Permission Builder

### Admin Dashboard Login
![Admin Dashboard Login](http://i.imgur.com/gcghB6I.png)

1: Login or sign up using the Admin Dashboard

### Admin Dashboard Landing Page
![Admin Dashboard Landing Page](http://i.imgur.com/Gpdg5DC.png)

2: This is the landing page a logged in user will see.

### My Application List
![My Application List](http://i.imgur.com/vNh8f62.png)

3: Once a Client has been registered using the "_Register Client_" link in the navigation bar a list of Application will appear here on the "_My Apps_" page. Clicking on "**Manage App Permission**" Will take you to the details page.

### Application Detail Page
![Application Detail Page](http://i.imgur.com/0P2SX8D.png)

4: Clicking "**Add new app permission**" Will bring you to the Permission Builder. 

### Permission Builder
![Permission Builder](http://i.imgur.com/4Z9kEUj.png)

5: Enter the list of type_ids of the type openi_types the application requires.

### Editing Permission
![Editing Permission](http://i.imgur.com/AryWmZj.png)

6: Clicking "**Start Editing**" will bring up a multitude of these boxes where the type of permission can be selected for either "_App_" or "_Cloudlet_" level access

### Permission Manifest
![Permission Manifest](http://i.imgur.com/YAiBF7F.png)

7: This is the Permission JSON object that can be sent to the OPENi Platform using the API or the "**Persist Permission**" Button

### Persisted Permissions With Type Reference
![Persisted Permissions](http://i.imgur.com/0PlAE29.png)
![With Type Reference](http://i.imgur.com/i5DXd2t.png)

8: Once the Permission have been stored, the app details page will show the permission of the application.

***

## Service Enabler Permissions

**Proceed as before until Step 5.**

### Add Service Enabler
![Add Service Enabler](http://i.imgur.com/IIFaobb.png)

6:Click **Add Service Enabler** to see a list of Platform Service Enablers

### Select Service Enabler
![Select Service Enabler](http://i.imgur.com/BkNKew3.png)

7: Select the SE to use within your application.

### Confirm Service Enabler
![Added Service Enabler](http://i.imgur.com/wKhazpt.png)

8: The SE will then appear in the middle section of the screen to confirm its use within the application.

### Service Enabler JSON
![Service Enabler JSON](http://i.imgur.com/Fc1Bonz.png)

9: It will also appear in the permission manifest on the right hand side.

### App Detail Page
![App Detail Page](http://i.imgur.com/u8LvlNq.png)

10: Once persisted the SE can be seen on the application detail page.

### SE Permission Dialog
![SE Permission Dialog](http://i.imgur.com/TKQuNDM.png)

11: With an SE added to your application the permission dialog should look similar to this.

***

Example Permission JSON:

```
[
  {
    "ref": "t_5d64c0d9aec202b3640d6299a77c1509-791",
    "type": "type",
    "access_level": "APP",
    "access_type": "CREATE"
  },
  {
    "ref": "t_5d64c0d9aec202b3640d6299a77c1509-791",
    "type": "type",
    "access_level": "APP",
    "access_type": "READ"
  },
  {
    "ref": "t_5d64c0d9aec202b3640d6299a77c1509-791",
    "type": "type",
    "access_level": "APP",
    "access_type": "UPDATE"
  },
  {
    "ref": "t_5d64c0d9aec202b3640d6299a77c1509-791",
    "type": "type",
    "access_level": "APP",
    "access_type": "DELETE"
  },
  {
    "ref": "Discovery Service",
    "cloudlet"
    "type": "service_enabler"
  }
]
```