> You must use SSL on the website or application using SSA

1. Go to https://www.supersimpleauth.com/ sign up for an account

2. Create a domain, a domain in SSA (Super Simple Auth) is an organization of roles, claims, and users. No roles or claims need to be created to use SSA, these are extra features to give you more control over authorization in your applications. Multiple applications can use one domain. **It very important to keep your domain key private. **

3. Once you have created the domain, you are given a key for the domain. This is used to authorize the use of domain. It is like an API key. It is very important that you keep this domain key private. It can be used to exploit your applications. It is the password for to use the domain created. You can generate a new key if it gets compromised.  