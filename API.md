#Server API:
```
jettyServer() // create a jetty server instance

get(String url, Controller controller) // register controller to url with get method only.

post(String url, Controller controller) // register controller to url with post method only.

put(String url, Controller controller) // register controller to url with put method only.

delete(String url, Controller controller) // register controller to url with delete method only.

all (String url, Controller controller) // register controller to url with all method.

use(Middleware middleware) // register middleware. Middleware will be executed before controller.
```
**if a url could be matched by multiply controllers, it would choose the first matched controller**
