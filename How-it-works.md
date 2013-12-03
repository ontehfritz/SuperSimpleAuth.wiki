How does SuperSimpleAuth work? 

It can be broken down into three main components: domain management (www.supersimpleauth.com), authentication and authorization engine (api.supersimpleauth.com) and client drivers or wrappers that make calls to api.supersimpleauth.com. 

Domain management (www.supersimpleauth.com):
This is where a manager account is created. This is the starting point to using SSA. You create a domain per application or many applications can use one domain. When you create a domain you give it a name and it generates a domain key. The domain key and domain name are used by the applications you are developing.

In a domain you can create roles and claims, and assign roles and claims to users. In domain management you do not and cannot create users. Users are created through the API/Drivers/Wrappers. User creation should only happen by user of your application. You do not have to use the authorization functions of SSA these are optional(Roles and claims). 