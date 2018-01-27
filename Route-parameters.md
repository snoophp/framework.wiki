[Index](https://github.com/snoophp/framework/wiki) >
[HTTP routing](https://github.com/snoophp/framework/wiki/HTTP-routing) >
Route parameters

## Using route parameters

Route parameters allows you to define parts of the request route as parameters:

```
$router->get("user/{username}", function($request, $args) { /* ... */ });
```

Parameters are enclosed in brackets and are available in `$args` array:

```php
... { return Response::json(["email" => User::find($args["username"])->email]); }
```

It is possible to define multiple parameters:

```php
$router->get("user/{user_id}/post/{post_id}", function($request, $args) { /* Availables as $args["user_id"] and $args["post_id"] */ });
```

> Note that integers and decimal values are automatically cast to `int` and `float`

[Model & Database >](https://github.com/snoophp/framework/wiki/Model-&-Database)