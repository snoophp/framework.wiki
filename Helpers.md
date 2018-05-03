A list of functions available globally:

## `from_json($content, $assoc = false)`

Alias for `json_decode()`,

> @see [json_decode](http://php.net/manual/en/function.json-decode.php)

## `path($name, $safe = false)`

Get the absolute path of a file/directory relative to the root directory.

- `$name`: path realative to root directory
- `$safe`: if `true` return path only if exists, otherwise return false

**return** the absolute path or false if `$assoc = true` and file/folder does not exists

## `read_file($path)`

An alias for `file_get_contents()` which uses `path()`

> @see [file_get_contents](http://php.net/manual/en/function.file-get-contents.php)

...