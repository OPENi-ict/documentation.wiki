# Service Enabler

***

Create a [new user](https://demo2.openi-ict.eu/api-docs/?auth=true#!/auth/createUser) for the SE if you have not created on already.

1: Log in with your SE developer user using the Auth API [here.](https://demo2.openi-ict.eu/api-docs/?auth=true#!/auth/login) 


2: Use the __session key__ from logging in to create an SE [here.](https://demo2.openi-ict.eu/api-docs/?auth=true#!/auth/createClient)

__N.B.__ The JSON for the SE should look like the following

```
{
  "name": "Discovery Service",
  "isSE": true,
  "description": "This service enables apps to add social networks features by allowing them search for other users of the app"
}
```

__Note '"isSE": true' is a required field for Service Enablers__

---

### Using a Service Enabler

A User should never authenticate with a Service Enabler directly. 

Instead the Service Enabler is added the the permission for an Application and the SE-Application permission pairing is handled on the core platform. see [here](https://github.com/OPENi-ict/documentation/wiki/Permission-Builder#service-enabler-permissions).
