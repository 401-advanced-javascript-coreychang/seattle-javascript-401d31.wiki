# OAuth 2 Simplified 
### https://aaronparecki.com/oauth-2-simplified/
## Roles
### The Third-Party Application: "Client"
the client tries to get access to the users account, but need permission to do so. 

### The API: "Resource Server"
API server used to access the user's information.

### The Authorization Server
This is the server that presents the interface where the user approves or denies the request. In smaller implementations, this may be the same server as the API server, but larger scale deployments will often build this as a separate component.

### The User: "Resource Owner"
The person who is giving access to some of their account info. 

## Authorization
The first step of **OAuth 2** is to get authorization from the user. For browser-based or mobile apps, this is usually accomplished by displaying an interface provided by the service to the user.

**OAuth 2** provides several "grant types" for different use cases. The grant types defined are:

* Authorization Code for apps running on a web server, browser-based and mobile apps
* Password for logging in with a username and password
* Client credentials for application access
* Implicit was previously recommended for clients without a secret, but has been superseded by using the Authorization Code grant with no secret.


