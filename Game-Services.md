The game services are implemented by **org.wgs.service.game.Module** class, that must be registered to the WampApplication context.

##### In Glassfish 4: #####

The project WgsWebApp includes the class "WgsApplicationConfig" class, that registers the module and defines a websocket endpoint in the "/wgs" uri context, using the JSR-356 specification (Java API for WebSockets).


##### In the standalone server: #####

Set up the uri and the org.wgs.service.game.Module in the "wgs.properties" configuration file:

```html
docroot=../wwwroot

contexts=wgs
context.wgs.uri=/wgs
context.wgs.modules=org.wgs.service.game.Module
```

### Provided services ###

The project WgsWebApp includes the "js/wamp2.js" and "js/wgs-client-2.0.js" JavaScript libraries with functions to easily use the game services RPCs and basic WAMP communications:


##### WGS functions:#####

* **openIdConnect(provider, code, onstatechange)**
* **login(nick, password, callback(state,args))**: connection with WAMP-CRA authentication (callback with user information, but no permission information).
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

##### WAMP v2 functions: #####

* **newid()**
* **heartbeat(timeout, discard)**
* **call(cmd, args, argsKw, options)**
* **cancelCall(callID, options)**
* **registerRPC(options, procedureURI, callback)**
* **unregisterRPC(options, procedureURI, callback)**
* **subscribe(topicURI, event_cb, metaevent_cb, options)**
* **unsubscribe(topic, event_cb, metaevent_cb, options)**
* **publish(topic, payload, payloadKw, options)**
* **authreq(authKey, authExtra, callback)**: WAMP-CRA request
* **auth(signature, callback)**: WAMP-CRA authenticatation
* **connect(onstatechange)**: simple connection (without user authentication)
* **login(user, password, callback(state,args))**: connection with WAMP-CRA authentication (callback with permission information, but no user information)
* **send(msg)**
* **close()**
