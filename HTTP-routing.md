[Index](https://github.com/snoophp/framework/wiki) > HTTP routing

## Routing

When a visitor makes a request on the website the request is passed to a router that possibly handles the request and sends back a response to the client. This process consists of these steps (using SnooPHP project):

- incoming request is forwarded to `public/index.php` (unless the requested file exists)
- the `bootstrap.php` script is loaded and routers defined in `config/*` files are registered
- each router tries to handle the request. A request is matched if a route with the correct method and a matching url is find.
- if a request is matched, the response is parsed
- if multiple routers can match a request, only the first (in order of declaration) will match the request.
- if no router is able to handle the request the error script (if defined) of the matching router is executed or a generic 404 error is sent to the client


[Basic routing >](https://github.com/snoophp/framework/wiki/Basic-routing)

[The Request class >](https://github.com/snoophp/framework/wiki/The-Request-class)

[The Response class >](https://github.com/snoophp/framework/wiki/The-Response-class)

[Route parameters >](https://github.com/snoophp/framework/wiki/Route-parameters)