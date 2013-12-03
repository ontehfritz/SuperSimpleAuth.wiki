This section goes through ways to use SSA to maintain a high level of security for your websites or applications. 

1. `while(true){ Always, always, always use SSL/HTTPS with SSA }`. If you plan on on using SSA without SSL in production, we will not provide support or will not be held responsible for anything that happens to your account or your projects, websites, applications, or anything else developed.

2. When developing or testing create a testing domain. This way you can develop without SSL. Then no harm is done if someone does exploit your development projects. 

3. Use supported wrappers or drivers. Yes, you can develop your own wrapper from api.supersimpleauth.com and we encourage you to experiment. However be hesitant when using a wrapper or driver that is not officially available from supersimpleauth.com. If you have an awesome driver you would like people to use let us know, we will be happy to try it out, and if it meets a nice level of quality we will be more than happy to make it an official driver or wrapper.  

4. Please validate the AuthToken. An AuthToken is created when a user is authenticated on your domain. You can validate this on each request by calling the validate method from the web api or one of the wrappers. Yes, it may have a bit of overhead, but we will do our best to make SSA high performance and this is our goal. 

5. Encrypt domain key in config files, each framework has different ways of encrypting sensitive configuration s. Look into your framework of choice and please follow the framework guidelines. 
