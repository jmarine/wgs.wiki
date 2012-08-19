The WSG module provides user registration/authentication and group joining/communications services for multi-player online games.

Configuration example:

```html
docroot=../wwwroot

contexts=wsgservice
context.wsgservice.uri=/wsgservice
context.wsgservice.modules=com.github.jmarine.wampservices.wsg.Module
```