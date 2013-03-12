It is very easy to add new functions that can be called by WAMP clients:

1) Create a new Java class that extends **WampModule**. The class must have a constructor with 1 parameter of type [WampApplication](https://github.com/jmarine/wampservices/wiki/API-classes#wiki-WampApplication).

2) Overrides the abstract method **getBaseURL** to specify the procURI or the base URI of the procedures that will be implemented (including the "#" separator).

3) To develop new RPCs, define the methods as **public** and use the **@WampRPC** annotation (it has an optional "name" parameter to change the Java method name for the WAMP clients). You can also override the "onCall" method to intercept the RPCs, and add new business logic.

Code example:

```java
package org.acme.myapp;

import com.github.jmarine.wampservices.WampApplication;
import com.github.jmarine.wampservices.WampModule;
import com.github.jmarine.wampservices.WampRPC;
import com.github.jmarine.wampservices.WampSocket;
import org.codehaus.jackson.node.ArrayNode;

public class MyModule extends WampModule
{
    private WampApplication wampApp = null;

    public MyModule(WampApplication app) {
        super(app);
        this.wampApp = app;
    }

    @Override
    public String getBaseURL() {
        return "http://mycompany.domain/myservice#";
    }

    @WampRPC(name="sum")
    public int sumArguments( /* WampSocket socket, */ ArrayNode args) throws Exception {
        int sum = 0;
        for(int i = 0; i < args.size(); i++) {
           sum += args.get(i).asInt();
        }
        return sum;
    }

    // NOTE: the method is not public neighter annotated with "WampRPC",
    // but "onCall" method can intercept the RPC and invoke it.
    private int multiplyArguments( /* WampSocket socket, */ ArrayNode args) throws Exception {
        int retval = args.get(0).asInt();
        for(int i = 1; i < args.size(); i++) {
           retval *= args.get(i).asInt();
        }
        return retval;
    }


    @Override
    public Object onCall(WampSocket socket, String method, ArrayNode args) throws Exception {
        if(method.equals("multiply")) return multiplyArguments(args);
        else return super.onCall(socket, method, args);  // to invoke the methods annotated with "WampRPC"
    }

}
```


4) Finally, attach the modules to the WAMP application context (uri):

* For "WampServer" (standalone server): specify the canonical name of the classes in the "context.yourContextName.modules" property of the "wampservices.properties" configuration file (separated by ',')


Configuration example:

```html
docroot=../wwwroot

contexts=wamp1
context.wamp1.uri=/myuri
context.wamp1.modules=org.acme.myapp.MyModule
context.wamp1.topics=https://github.com/jmarine/wampservices#topic1,https://github.com/jmarine/wampservices#topic2

```


* For GlassFish 4+: Create a class derived from WampEndpoint with @WebSocketEndpoint annotation (to configure the URI of the WebSocket application). Then, override onApplicationStart method to register the module classes and the needed topics, that will be used in your endpoint. And finally, define the following 3 methods:
  + wsOpened: annotated with @WebSocketOpen that calls to super.onOpen.
  + wsClosed: annotated with @WebSocketClose that calls to super.onClose.
  + wsError: annotated with @WebSocketError that calls to super.onError.

Code example:
```java
import com.github.jmarine.wampservices.WampApplication;
import com.github.jmarine.wampservices.WampEndpoint;
import javax.websocket.CloseReason;
import javax.websocket.EndpointConfig;
import javax.websocket.Session;
import javax.websocket.OnClose;
import javax.websocket.OnError;
import javax.websocket.OnOpen;
import javax.websocket.server.ServerEndpoint;


@WebSocketEndpoint(value="/myuri", configurator=WampApplication.class, subprotocols={"wamp"})
public class MyEndpoint extends WampEndpoint
{
    @Override
    public void onApplicationStart(WampApplication app) { 
        super.onApplicationStart(app);
        app.registerWampModule(org.acme.myapp.MyModule.class); 
        app.createTopic("https://github.com/jmarine/wampservices#topic1", null);
        app.createTopic("https://github.com/jmarine/wampservices#topic2", null);
    }
    
    @OnOpen
    public void wsOpened(Session session, EndpointConfig endpointConfiguration) {
        super.onOpen(session, endpointConfiguration);
    }

   
    @OnClose
    public void wsClosed(Session session) {
        super.onClose(session, null);;
    }

    @OnError
    public void wsError(Session session, Throwable thr) {
        super.onError(session, thr);
    }

}

```
