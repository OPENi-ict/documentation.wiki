### Server-Sent Events
In order to complete this tutorial two objects are required.

Create each objects within the same Cloudlet. Record both the objectID and the CloudletID for each. Using these 2 objects we will create 2 SSE notifications, one object based and one cloudlet based.

The first is a subscription that focuses on a single object within a cloudlet, if this object is changed then a notification is triggered. Note that the object type must be included when creating the notifications.

**N.B.** Place your recorded IDs into the JSON below.

```
{
    "cloudletid"       : [CloudletID],
    "typeid"           : [OPENiTypeID],
    "objectid"         : [ObjectID],
    "notification_type": "SSE"
}
```

This second subscription is a cloudlet level subscription. If an object of the selected OPENi type within this cloudlet is changed a notification will be sent out.

```
{
    "cloudletid"       : [CloudletID],
    "typeid"           : [OPENiTypeID],
    "notification_type": "SSE"
}
```
Using the Cloudlet API UI create these subscriptions and record the IDs returned.

Once the Subscriptions are created we can see the notifications in action. The OPENi example page is included in the mongrel2 git project. The url path for the example page is /sse.html

This path alone will not show you any notifications, the page needs a url parameter to accomplish this.

The url parameter is ?sse= and may look something like this:

* /sse.html?sse=s_subs1-134+s_subs2-166

The url can take multiple subscription IDs separated by a "+".

---

### Google Cloud Messaging
Subscription for Google Cloud Messaging follow a similar pattern to the previous subscriptions. It allows both object level or cloudlet level subscriptions.

```
{
    "cloudletid"       : [CloudletID],
    "typeid"           : [OPENiTypeID],
    "objectid"         : [ObjectID],
    "notification_type": "GCM",
    "endpoint"         : [Android Device Registration ID]
}
```

The Platform will send a GCM notification to the Android Device endpoint when it detects a change in the cloudlet that requires a notification.

---

### The Dashboards

A Subscription interface exists on the Admin and User dashboards.

![User Dashboard](http://i.imgur.com/YI5Oo7D.png)

The subscription interface is access via the _Subscriptions_ navigational item. The below example is a view of the _Add Subscription_ page where users can update their subscriptions.

![Add Subscription](http://i.imgur.com/8Up5WYI.png)


