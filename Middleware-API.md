Middleware is user defined code block runs before controllers. User could register any middlewares as needed. middlewares will be executed as registered sequence. 

User could either extends AbstractMiddleware or implements Middleware to custom his own middleware.

###Exception
Middleware support 2 exceptions. one is ```JxpressMiddlewareIgnoreException```, if it was thrown, current middle will not executed but others will not infected; the other one is ```JxpressMiddleAbortException```, this Exception will terminate all following middle once it was thrown.

```Java
preProcess(HttpServletRequest request) // process request
postProcess(HttpServletResponse response) // process response

```

