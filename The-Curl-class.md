[Index](https://github.com/snoophp/framework/wiki) >
The Curl class

The **Curl** class offers an easy-to-use interface to perform server-side http requests, built on top of the [PHP cURL library](http://php.net/manual/en/book.curl.php).

## Performing a simple request

The `Curl` class is an abstract class, so it cannot be instantiated. Instead you should use one of the following classes:

- `Get` perform GET requests
- `Post` perform POST requests
- `Put` perform PUT requests
- `Delete` perform DELETE request

> to use other methods you must extend the `Curl` class

A simple GET request to google:

```php
<?php

use SnooPHP\Http\Curl\Get;

$curl = new Get("https://www.google.com");
if ($curl->success()) echo $curl->content();
```

By default the class constructor automatically sends the request and saves the content fo the response, which is retrieved via `content()`.

## Retrieving content

All requests are initialized with the `CURLOPT_RETURNTRANSFER` option. The response content is saved in the instance and can be accessed as many times as necessary.

If the response has a `Content-Type: application/json` header, you can pass `true` to `content()` to get the decoded php object:

```php
$curl = new Get("https://some.api.com/v/path/to/resource");
if ($curl->success()) $result = $curl->content(true);
```

The `Content-Type` header of the response is saved in the instance and can be read with `contentType()`.

## Response status code

To check if the request was successful you can use `success()`. This method returns `true` if the response code is not `4xx` or `5xx`.

You can also get the exact status code with `code()`.

## Posting data

Data can be post using the `Post` class. Its constructor accept a string or an array of parameters after the url:

```php
$curl = new Post("https://some.api.com/v/path/to/resource", ["login" => "Linus", "password" => "xxx"]);
```

If a string is passed, the `Content-Type: application/x-www-form-urlencoded` is automatically appended to the request, otherwise data is sent with the `Content-Type: multipart/form-data` header.

## Appending headers

A third/second argument allows you to define other headers to be append to the request:

```php
$curl = new Get("https://some.api.com/v/path/to/resource", ["Identity" => "Snoopy", "Authorization" => "xxx"]);
```

`Identity: Snoopy` and `Authorization: xxx` headers will be appended to the request.

[Working with views >](https://github.com/snoophp/framework/wiki/Working-with-views)