The WSG module provides user registration/authentication and group joining/communications services for multi-player online games.

Standalone server configuration example ("wampservices.properties"):
--------------------------------------------------------------------

```html
docroot=../wwwroot

contexts=wsgservice
context.wsgservice.uri=/wsgservice
context.wsgservice.modules=com.github.jmarine.wampservices.wsg.Module
```


API functions:
--------------
The project WampServicesWAR provides the "wsgclient.js" JavaScript library with functions to use game services RPCs and basic WAMP communications:

##### WSG functions:#####

* **login(nick, password, callback)**
* **register(nick, password, email, callback)**
* **listApps(filterByDomain, callback)**
* **listGroups(appId, callback)**
* **newApp(name, domain, version, min, max, delta, observable, dynamic, alliances, ai_available, roles, callback)**
* **deleteApp(appId, callback)**
* **openGroup(appId, gid, options, callback)**: 
You can use a "null" value in "gid" parameter to create a new group, or the value "automatch" to only create a new group when there isn't any group with empty slots. The possible options are: "hidden" (true/false) and a "password" (if the group is going to be restricted).
* **updateGroup(appId, gid, state, data, automatch, hidden, observable, dynamic, alliances, callback)**
* **updateMember(appId, gid, state, slot, sid, usertype, nick, role, team, callback)**
* **sendGroupMessage(gid, data, callback)**
* **sendTeamMessage(gid, data, callback)**
* **exitGroup(gid, callback)**

##### Basic WAMP functions: #####

* **prefix(prefix, url)**
* **call(cmd, args, isOnlyOneArrayArg)**
* **subscribe(topic, callback, clientSideOnly)**
* **unsubscribe(topic, callback, clientSideOnly)**
* **publish(topic, event)**
