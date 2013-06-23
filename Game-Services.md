The game services are implemented by **org.wgs.core.Module** class, that must be registered to the WampApplication context.

##### In Glassfish 4: #####

The project WgsWebApp includes the class "WgsApplicationConfig" class, that registers the module and defines a websocket endpoint in the "/wgs" uri context, using the JSR-356 specification (Java API for WebSockets).


##### In the standalone server: #####

Set up the uri and the org.wgs.core.Module in the "wgs.properties" configuration file:

```html
docroot=../wwwroot

contexts=wgs
context.wgs.uri=/wgs
context.wgs.modules=org.wgs.core.Module
```

### Provided services ###

The project WgsWebApp includes the "js/wgsclient.js" JavaScript library with functions to easily use the game services RPCs and basic WAMP communications:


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

