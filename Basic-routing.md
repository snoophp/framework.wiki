[Index](https://github.com/snoophp/framework/wiki) >
[HTTP routing](https://github.com/snoophp/framework/wiki/HTTP-routing) >
Basic routing

The `Router` class is the class responsible for taking an incoming request and matching it against its registered routes.

It is possible to have multiple routes: this can be useful to keep your code organized (e.g. splitting routes in different files)

## Creating and registering a router

To create a basic router create a new instance of the `Router` class:

```
use SnooPHP\Http\Router;
$router = new Router();
```

A base can be defined for a router. For example `$router = new Router("/admin");` has a base `/admin` and all routes created on this router will inherit the base (e.g. route `/dashboard` becomes `/admin/dashboard`)

Routers must be registered using the `register_router` global function:

```
register_router($router);
```

In general one router is sufficient, you may want to use multiple routers with different bases just to keep your routes organized.

## Defining routes

Routes are identified by the tuple <url, method> and defined using any of the following methods:

```
$router->get("/", function() {});
$router->post("/", function() {});
$router->put("/", function() {});
$router->delete("/", function() {});
```

The second parameter is a Callable that is called if the route is matched against an incoming request. The function should return a `Response` object, `false` or `null`. If `false` is returned the other routes have a chance at matching with the request, otherwise the response is parsed.

[The Request class >](https://github.com/snoophp/framework/wiki/The-Request-class)