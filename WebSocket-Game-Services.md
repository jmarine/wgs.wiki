The WGS module provides the following services for multi-player online games:
* local user registration/authentication.
* authentication with remote social sites via OpenID Connect specification.
* group creation/joining/listing (classified by applications and domains)
* communication between users of each group 
(including broadcast to all group members, and multicast to members of the same team).


Standalone server configuration example ("wampservices.properties"):
--------------------------------------------------------------------

```html
docroot=../wwwroot

contexts=wgs
context.wgs.uri=/wgs
context.wgs.modules=com.github.jmarine.wampservices.wgs.Module
```


API functions:
--------------
The project WampServicesWAR provides the "wgsclient.js" JavaScript library with functions to use game services RPCs and basic WAMP communications:

##### WGS functions:#####

* **openIdConnect(provider, code, onstatechange)**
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
* **setSubscriptionStatus(socket, topicName, newStatus)**

##### Basic WAMP functions: #####

* **prefix(prefix, url)**
* **call(cmd, args, isOnlyOneArrayArg)**
* **subscribe(topic, event_cb, metaevent_cb, options)**: available options:
  + "clientSideOnly": allows to register callbacks on the client-side without sending a "SUBSCRIBE" message to the server (that can be useful when the subscription is implicity registered on the server-side module).
* **unsubscribe(topic, event_cb, metaevent_cb, clientSideOnly)**
* **publish(topic, event)**

