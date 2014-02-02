The code is divided in two projects (compatible with [NetBeans 7.4](http://www.netbeans.org)):

* WgsAPI: This is a server-side library. It also includes the org.wgs.util.Server class that implements a standalone web server with support of websockets communications (based on [Tyrus](http://tyrus.java.net) and [Grizzly](http://grizzly.java.net)).
* WgsWebApp: This is a JavaEE web application with examples that can be integrated with GlassFish 4 application server.