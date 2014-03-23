The code is divided in two projects (compatible with [NetBeans 8.0](http://www.netbeans.org)):

* WgsAPI: This is a server-side library (JSR-365 compatible). It also includes the org.wgs.util.Server class that implements a standalone web server with support of websockets communications (based on [Tyrus](http://tyrus.java.net) and [Grizzly](http://grizzly.java.net)).
* WgsWebApp: This is a JavaEE web application with examples that can be integrated with GlassFish 4 application server. It also include the libraries "wamp.js" and "wgs-client-2.0.js" for browser-based clients.