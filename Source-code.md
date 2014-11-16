The code is divided in two projects (compatible with [NetBeans 8.0](http://www.netbeans.org)):

* WgsAPI: This is a server-side library (JSR-365 compatible). It also includes the org.wgs.util.Server class that implements a standalone web server with websockets support (based on [Tyrus](http://tyrus.java.net) and [Grizzly](http://grizzly.java.net) libraries).
* WgsWebApp: This is a sample web application to integrate WGS API with JavaEE 7 application servers. It also includes the libraries "wamp2.js" and "wgs-client-2.0.js" for browser-based clients.