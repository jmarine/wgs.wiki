### Quick installation (with Docker) ###

You can easily create your own private WGS server with Docker:

```
> docker pull jmarine/wgs

> export NET=dmz
> docker network create $NET
> docker volume create --name wgs-etc
> docker volume create --name wgs-data
> docker volume create --name wgs-wwwroot
> docker run -d --name wgs-master --hostname=wgs-master -p 8080:8080 -p 15270:15270 --net=$NET -v wgs-data:/var/opt/wgs -v wgs-etc:/etc/opt/wgs -v wgs-wwwroot:/var/www/html -v /local/game:/var/www/html/game jmarine/wgs
```
It starts a web server at port **8080** and an embedded Derby database at port **15270**<br />
(user: APP, password: adminadmin).

Also, you can create a cluster of federated nodes:
```
> docker run -d --env WGS_NODE_TYPE=federated --env WGS_MASTER_NODE=wgs-master --name=wgs-federated-01 --hostname wgs-federated-01 -p 8081:8080 --net=$NET -v wgs-etc:/etc/opt/wgs -v wgs-wwwroot:/var/www/html  -v /local/game:/var/www/html/game jmarine/wgs
> docker run -d --env WGS_NODE_TYPE=federated --env WGS_MASTER_NODE=wgs-master --name=wgs-federated-02 --hostname wgs-federated-02 -p 8082:8080 --net=$NET -v wgs-etc:/etc/opt/wgs -v wgs-wwwroot:/var/www/html  -v /local/game:/var/www/html/game jmarine/wgs
> docker run -d --env WGS_NODE_TYPE=federated --env WGS_MASTER_NODE=wgs-master --name=wgs-federated-03 --hostname wgs-federated-03 -p 8083:8080 --net=$NET -v wgs-etc:/etc/opt/wgs -v wgs-wwwroot:/var/www/html  -v /local/game:/var/www/html/game jmarine/wgs
...
```

See [post-installation instructions](https://github.com/jmarine/wgs/wiki/Installation#post-installation-instructions).


### Installation instructions (without Docker) ###

##### Project setup #####

A database is required for data persistence. By default, the WGS standalone server uses an embedded Derby database instance.

So, you will probably need to configure the "wgs.properties" file with the database's access parameters (JDBC driverClassName, url, username and password), HTTP/S ports to be used, optional clustering parameters, and application contexts.


##### Building #####

You can use NetBeans to open the WgsAPI project, add JDBC drivers, and build it.

Or you can use Maven 3.8.6 building tool (default configuration with embedded Derby database):
```
> mvn -Duser.home=/path/WgsAPI install
```


##### Running (standalone server) #####

```
> java -Djava.util.logging.config.file=logging.properties -Dderby.drda.host=127.0.0.1 -Dderby.drda.portNumber=15270 -jar target/WgsAPI.jar wgs.properties
```
Also, you can set other parameters to configure Java heap size, logging properties, etc.


### Post-installation instructions ###

##### Create applications #####

When the WGS server is running, you can access the [WGS's administration page](http://localhost:8080/admin.html), to create/setup the game names (and other settings like roles, min/max user count by group, etc.).

*Important note:* Docker image only supports "chess", "chess960", "checkers", "draughts", "dama" and "breakthrough" games.


##### OAuth 2.0 #####

To authenticate users with OAuth 2.0 providers (Google, Facebook, etc), you generally have to create an API key in their administration console. Then, you have to manually insert the client id/key, and the provider URLs in the database.

For example, to allow access with Google's accounts. You have to create a new OAuth 2.0 credential ID from Google's developer console, and configure the database:

```sql
INSERT INTO APP.OIDC_PROVIDER (PROVIDER_DOMAIN, ACCESS_TOKEN_URL, AUTH_ENDPOINT_URL, DYNAMIC, REGISTRATION_URL, USERINFO_URL) 
VALUES ('accounts.google.com', 'https://accounts.google.com/o/oauth2/token', 'https://accounts.google.com/o/oauth2/auth', 0, 'https://accounts.google.com/o/oauth2/register', 'https://www.googleapis.com/oauth2/v1/userinfo');

INSERT INTO APP.OIDC_CLIENT (REDIRECT_URL, CLIENT_EXPIRATION, CLIENT_ID, CLIENT_SECRET, REGISTRATION_ACCESS_TOKEN, REGISTRATION_CLIENT_URI, PROVIDER_DOMAIN) 
VALUES ('http://YOUR_DOMAIN/GAME_NAME/oauth2callback.html?provider=accounts.google.com', NULL, 'YOUR_CLIENT_ID', 'YOUR_CLIENT_SECRET', NULL, NULL, 'accounts.google.com');
```

##### GCM notifications #####

Use the Google's developer console, and create a new project name (i.e: "Your Project Name"). Enable "Google Cloud Messaging for Android"  and "Google+" APIs. Then, create an API credential ID, and save the key in the file "GCM-Your_Project_Name.key" (at the server's working directory). Finally, set the "oauth2ClientName" variable of the application with the project name ("Your Project Name" in this example).



