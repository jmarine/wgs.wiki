* [WampApplication](#WampApplication)
* [WampEndpoint](#WampEndpoint)
* [WampException](#WampException)
* [WampModule](#WampModule)
* [WampSocket](#WampSocket)
* [WampTopic](#WampTopic)

------------------
<a name="WampApplication"/>
##### WampApplication methods #####

It provides WAMP services, and does the communications between the clients. It has the following methods to help the development of modules:

* **createTopic(String topicFQname, WampTopicOptions options)**: dinamically creates a new topic to be used by WAMP clients.

* **getTopic(String topicFQname)**: gets a WampTopic by its fully qualified name.

* **removeTopic(String topicFQname)**: dinamically removes a topic.

* **publishEvent(String publisherId, WampTopic topic, JsonNode event, Set<String> excluded, Set<String> eligible)**: broadcast an EVENT message with the "event" object data to the "eligible" list of clients (sessionIds), with the exception of the clients in the "excluded" list (sessionIds).


------------------
<a name="WampEndpoint"/>
##### WampEndpoint methods #####
It represents a websocket endpoint (URI), and implements the WAMP specification. It has the following methods:

* **getWampApplication()**: return a reference to the WAMP services provider.

* **getSession()**: returns the current websocket's session

* **onApplicationStart()**: it can be overriden to intercept the first time that the endpoint class is created, and initialize the needed topics and WAMP modules for the websocket application.

------------------------------
<a name="WampException"/>
##### WampException methods ######

It allows to propagate error information to clients (to generate CALLERROR messages from RPCs).

* **WampException(errorURI, errorDesc)**: Constructor with errorURI and errorDesc information.

* **WampException(errorURI, errorDesc, errorDetails)**: Constructor with errorURI, errorDesc and errorDetails information.


------------------------------
<a name="WampModule"/>
##### WampModule methods #####

This is an abstract class that provides interceptor methods for WAMP events:

* **getBaseURL()**: it must be overriden to return the base URI of the RPCs / topic events to intercept.

* **getWampApplication()**: obtains a reference to the module's application context.

* **onConnect(WebSocket client)**: called when a client is connected to the application (URI).

* **onDisconnect(WebSocket client)**: called when a client is disconnected from the application (URI).

* **onCall(WebSocket client, String method, ArrayNode args)**: it can be overriden to add new RPCs.

* **onSubscribe(WampSocket client, WampTopic topic, WampSubscriptionOptions options)**: it can be overriden to intercept subscription requests to the topics. In this case, remember to call the superclass method before/after your business logic.
(i.e: to send an EVENT to the client, the method should be called before the publication).

* **onUnsubscribe(WampSocket client, WampTopic topic)**: it can be overriden to intercept unsubscription requests to the topics. Also, rembember to cal the superclass method before/after your business logic.

* **onPublish(WampSocket sourceClient, WampTopic topic, ArrayNode request)**: it can be overriden to intercept publish messages from clients. Remember to call the superclass method before/after your business logic.

* **onEvent(WampSocket sourceClient, WampTopic topic, JsonNode event, Set<String> excluded, Set<String> eligible)**: it can be overriden to intercept event message multicasting. Remember to call the superclass method before/after your business logic.


------------------------------
<a name="WampSocket"/>
##### WampSocket methods #####

It represents a connection with a WAMP client, and provides the following methods:

* **isActive()**: return true when the underlying socket is open.

* **normalizeURI(String curie)**: converts a CURIE to a fully qualified URI (using PREFIXES registered by the client).

* **publishEvent(WampTopic topic, JsonNode event, boolean excludeMe)**: broadcasts an EVENT message with the "event" object data to all clients subscribed in the topic (with the possibility to exclude the publisher).


------------------------------
<a name="WampTopic"/>
##### WampTopic methods ######

It represents a topic for PubSub services, and provides the following methods:

* **getURI()**: gets its topicURI.

* **getSocketIds()**: gets a list of sessionId of clients subscribed to the topic.

* **getSubscription(String sessionId)**: gets subscription information for the client with the specified sessionId.




