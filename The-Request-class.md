[Index](https://github.com/snoophp/framework/wiki) >
[HTTP routing](https://github.com/snoophp/framework/wiki/HTTP-routing) >
The Request class

## Inside route function

The router injects the current request in the route callback function when it gets called:

```php
$router->post("/login", function($request) {

	echo $request->input("username");
});
```

The `Request` object can be used to retrieve information about the current request. It is automatically populated with inputs (`$_GET`, `$_POST` or `php//input` in other cases) and headers.

Input can be accessed with `Request::input()` method, which accepts a string used to identify a specific input and a default value if the input is not found (otherwise `null` is returned). If called without parameters it returns an array containing all inputs:

```php
$startTime = $request->input("start_time", time());
$inputs = $request->input();
```

Files (e.g. blobs part of a `multipart/form-data` request) can be retrieved using `Request::file($file = null)`:

```php
$image_tmp = $request->file("image")["tmp_name"];
```

Similarly, headers can be retrieved with `Request::header()` method:

```php
$auth = $request->header("Authorization");
$headers = $request->header();
```

## Outside route function

It is a good idea to pass the request as a parameter to any object that needs to access request information. However it is possible to retrieve the current request using `Request::current()` static method:

```php
$request = Request::current();
$username = $request->("username", "Snoopy");
```

[The Response class >](https://github.com/snoophp/framework/wiki/The-Response-class)