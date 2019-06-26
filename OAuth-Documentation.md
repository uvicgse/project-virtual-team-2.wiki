**What is OAuth?**               
OAuth stands for 'Open Authorization'. OAuth provides clients a "secure delegated access" to server resources on behalf of a resource owner. 
OAuth2.0 allows accessing the resources of the resource owner by enabling the client applications on HTTP services such as GitHub and uses access tokens instead of client credentials.
 

**Why implement OAuth?**             
OAuth helps us in creating a secure passage for our access as compared to basic authentication. Currently, VisualGit is encrypting the username & password and storing it in **data.json** which is not the most secure way to store user's credentials.

**[OAuth Progress](https://github.com/uvicgse/project-virtual-team-2/issues/20)**

**Current UI of Application**    
![Before UI](https://user-images.githubusercontent.com/28711417/59329524-ede0c780-8ca3-11e9-813b-08cf37ef422f.png)


**UI of Application with OAuth**   
![after UI](https://user-images.githubusercontent.com/28711417/59329637-2ed8dc00-8ca4-11e9-8314-64038c913033.JPG)

**Note:** 
For future developers, you might also want to consider using another method/library to store Oauth app client id and secret in a more secure way. The current client id and secret will be revoked and for testing purposes please create your own Oauth app from https://developer.github.com/apps/building-oauth-apps/authorizing-oauth-apps/

**Useful links for OAuth Implementation:**  
1. [OAuth using Express](https://auth0.com/blog/securing-electron-applications-with-openid-connect-and-oauth-2/)
2. [OAuth using npm 'electron-oauth2' package](https://github.com/mawie81/electron-oauth2)