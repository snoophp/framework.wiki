[Index](https://github.com/snoophp/framework/wiki) >
[Model & Database](https://github.com/snoophp/framework/wiki/Model-&-Database) >
The Db class

The `Db` class provides an simple interface to interact with the PDO database connection.

## Query the database

You can perform a general query on the `master` database using `Db::query()` method.

```php
$result = Db::query("SELECT * FROM users WHERE name IS NOT NULL");
```

It returns an array containing retrieved tuples (if SELECT) or `false` if the query failed

It is possible to bind parameters like you would do using `PDOStatement::bindValue()` passing to the function an array of parameters like this:

```php
$result = Db::query("SELECT id, creation_time FROM posts WHERE user_id = :userId AND publish_time > :publishTime", ["userId" => Session::id(), "publishTime" => time()]);

if ($result !== false) { /* Query executed correctly */ }
```

## Managing transactions

`Db::beginTransaction()`, `Db::commit()` and `Db::rollback()` are simple wrappers for the omonymous PDO functions:

```php
Db::beginTransaction();
// Do stuff
if ($request->input("force", false)) Db::commit();
else Db::rollback();
```

## Get or set connection attribute

You can use `Db::attribute()` to get or set an attribute of the PDO connection.

```php
$errMode = Db::attribute(PDO::ATTR_ERRMODE);
if ($errMode !== PDO::ERRMODE_EXCEPTION) Db::attribute(PDO::ATTR_ERRMODE, PDO::ERRMODE_EXCEPTION);
```

## Get PDO instance

When the database config file is loaded a PDO connection is created for each database configuration. The PDO connection can be retrieved using `Db::instance` method:

```php
$conn = Db::instance("master");
```

[The Model class >](https://github.com/snoophp/framework/wiki/The-Model-class)