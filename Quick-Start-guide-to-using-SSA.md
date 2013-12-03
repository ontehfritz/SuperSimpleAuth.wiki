> You must use SSL on the website or application using SSA

1. Go to https://www.supersimpleauth.com/ sign up for an account

2. Create a domain, a domain in SSA (Super Simple Auth) is an organization of roles, claims, and users. No roles or claims need to be created to use SSA, these are extra features to give you more control over authorization in your applications. Multiple applications can use one domain. **It very important to keep your domain key private. **

3. Once you have created the domain, you are given a key for the domain. This is used to authorize the use of the domain. It is like an API key. It is very important that you keep this domain key private. It is the password to use the domain created. It can be used to exploit your applications. You can generate a new key if it gets compromised. Users cannot be modified even with the domain key compromised. Users control their own accounts.

4. Download one of the supported wrappers: https://www.supersimpleauth.com/ and follow the simple example applications. You will have to provide the wrapper with the domain name and the key. This will be verified on each request. 

5. Do one of the following tutorials: C#, Ruby