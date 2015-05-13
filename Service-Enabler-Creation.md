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
