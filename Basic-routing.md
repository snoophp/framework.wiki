[Index](https://github.com/snoophp/framework/wiki) >
[HTTP routing](https://github.com/snoophp/framework/wiki/HTTP-routing) >
Basic routing

## Creating and registering a router

To create a basic router create a new instance of the `Router` class:

```
$router = new \SnooPHP\Http\Router();
```

A base can be defined for a router. For example `$router = new Router("/admin");` has a base `/admin` and all routes created on this router will inherit the base (e.g. route `/dashboard` becomes `/admin/dashboard`)

Routers must be registered using `register_router` function:

```
register_router($router);
```

In general one router is sufficient, you may want to use multiple routers just to keep your routes organized

## Defining routes

Routes are identified by the tuple <route, method> and created using any of the following methods:

```
$router->get("/", function() {});
$router->post("/", function() {});
$router->put("/", function() {});
$router->delete("/", function() {});
```

The second parameter is a function that is executed if the route is matched with an incoming request. The router expects a `Response` object or `false` as the return value of the function. If `false` is returned the other routes have a chance at matching with the request, otherwise the response is parsed.

[The Request class >](https://github.com/snoophp/framework/wiki/The-Request-class)