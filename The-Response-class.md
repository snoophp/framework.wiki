[Index](https://github.com/snoophp/framework/wiki) >
[HTTP routing](https://github.com/snoophp/framework/wiki/HTTP-routing) >
The Response class

## Basic response

The response class is used to send back data to the client. A basic response consists of an HTML content, with no additional headers and a 200 response code:

```php
return new Response('<h1>Hello World</h1>'); // 200
```

The second parameter can be used to set a different response code, while the third parameter accepts a list of headers to append to the response:

```php
return new Response(json_encode(["status" => "NOT FOUND"]), 404, ["Content-Type" => "application/json"]);
```

## Special responses

A few dedicated response methods are available

### Json

```php
return Response::json(["status" => "OK", "user" => $user], 200);
```

Automatically encode content (object, array) and appends the `Content-Type: application/json` header to the response.

### Resource

```php
return Response::resource("profile-pictures/234.png", "image/png", true);
```

Search for the specified resource in `resources/` folder and returns the content. A `Content-Type` with the specified MIME type is appended to the response header. A third parameter determines if the php code contained in the resource should be evaluated before sending the resource.

### View

```php
return Response::view("dashboard", ["user" => $user], $request);
```

Returns corresponding view. An array of variables can be passed and it is made available in the view as `$args`. An optional request object is passed.

## Abort routing

Any time you can abort routing with `Response::abort()` static method:

```php
if (!$auth) Response::abort(403);
...
```

The `abort` method also accepts a message as a second parameter (array or objects are converted to json strings). The message should describe the error that caused the abort.

[Route parameters >](https://github.com/snoophp/framework/wiki/Route-parameters)