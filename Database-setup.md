[Index](https://github.com/snoophp/framework/wiki) > [Model & Database](https://github.com/snoophp/framework/wiki/Model-&-Database) > Database setup

## MySQL setup

SnooPHP can handle table migration. However database and user creation should be carried out externally. Here the procedure using the mysql cli interface (log in with root account):

```mysql
> create database <database_name>;
> create user <username>@localhost identified by <password>;
> grant all on <database_name>.* to <user_name>@localhost
```

Now open `/config/database.php` and replace the `master` database username, schema (database name) and password with the created ones.

```php
$dbConfig = [
	"master" => [
		"host"		=> "localhost",
		"schema"	=> "<database_name>",
		"username"	=> "<username>",
		"password"	=> "<password>"
	]
];
```

You may want to change the host if your database is hosted on a different machine.

## Creating tables

To create a new table create a php file named as the database configuration you want to use in `/database` (such a script for the `master` database already exists, usually you won't need to use other configurations) or copy and rename the `master` script:

```php
<?php

require_once __DIR__."/../bootstrap.php";
require_once __DIR__."/migration.php";

use SnooPHP\Model\Table;

/*********************
 * MASTER DATABASE
 * 
 * Here you can define
 * the master database
 *********************/
// <--

/**************
 * RUN SCRIPT
 * 
 * don't modify
 **************/
$schema = basename($argv[0], ".php");
for ($i = 1; $i < $argc; $i++)
{
	if (function_exists($argv[$i]."_all")) call_user_func($argv[$i]."_all", $schema);
}
```

Next, create a new instance of the `Table` class:

```php
$table = new Table("users"); // Name of the table
```

To add a varchar column use `Table::string()` method:

```php
$table->string("username");
```

The list of available columns is reported here:

| MySQL data type | method | description |
| --- | --- | --- |
| `INT[(<size>)]` | `int($name[, $size = 16])` or `integer($name[, $size = 16])` | create an integer column with a default size of 16 |
| `VARCHAR[(<size>)]` | `string($name[, $size = 255])` | create a varchar column with a default size of 255 |
| `TIMESTAMP DEFAULT CURRENT_TIMESTAMP` | `timestamp($name)` | create a timestamp, default to current time |
| `JSON` | `json($name)` | create a json column |
| `INT[(<size>)] UNSIGNED` | `uint($name[, $size = 16])` | create an unsigned integer column with default size 16 |
| `[id] INT[(<size>)] UNSIGNED AUTO_INCREMENT PRIMARY KEY` | `id([$name = "id[, $size = 16]])` | create an auto increment primary key |

It is possible to add any other type of column using `Table::add()` method:

```php
$table->add("description", "TEXT");
```

Modifiers can be used to alter the behaviour of a column:

| MySQL | method | description |
| --- | --- | --- |
| `NOT NULL` | `notNullable()` | define a column to be not null |
| `(<size>)` | `size($value)` | define a column size |
| `DEFAULT <default_value>` | `default($value)` | define a default value for the column |
| `UNSIGNED` | `unsigned()` | define a column to be unsigned |
| `AUTO_INCREMENT` | `autoIncrement()` | define a column to automatically increment |
| `ON UPDATE [CURRENT_TIMESTAMP]` | `onUpdate([$value = "current_timestamp"])` | define a column on update behaviour |

Primary, unique and foreign key constraints are also available:

| MySQL | method | description |
| --- | --- | --- |
| `CONSTRAINT KEY UK_<table_name>_<column_name> UNIQUE KEY (<column_name>)` | `unique()` | define a column to be unique |
| `CONSTRAINT KEY PK_<table_name>_<column_name> PRIMARY KEY (<column_name>)` | `primary()` | define a column to be the primary key for the table |
| `CONSTRAINT KEY FK_<table_name>_<column_name> FOREIGN KEY (<column_name>) REFERENCES <table>(<column>) [ON UPDATE ...] [ON DELETE ...]` | `references($table, $column[, $onDelete = null[, $onUpdate = null]])` | create a foreign constraint on column |

> Note that some modifiers, such as `unsigned` and `size`, are only applicable to certain data types. MySQL will raise an error at migration-time and the table won't be created.

Since column and modifier methods return a reference to the column, it is possible to concatenate multiple modifiers:

```php
$table->add("id", "int")->size(16)->unsigned()->autoIncrement()->primary();
// Same as $table->id();
```

After columns have been defined you must register the table, otherwise it won't be considered:

```php
register_table($table);
```

Finally run the script:

```shell
> php database/master.php migrate
```

Note that tables can be registered in any order, a simple algorithm computes dependencies (based on foreign keys) and establish (if possible) a feasible order of execution.

Other available commands are `drop` to drop all tables and `reset` to recreate from scratch:

```php
> php database/master.php drop
> php database/master.php reset # Drops and migrate
```

### Composite keys

It is possible to define composite keys (unique, primary, foreign).

```php
$comments = new Table("Model\Comment")
$table->uint("user_id")->primaryComposite();
$table->uint("post_id")->primaryComposite(true);
```

By setting the `$closeChain` parameter the current composite key chain is closed.

Similar methods are available to define composite unique and foreign keys:

| Type | method |
| --- | --- |
| `UNIQUE KEY` | `uniqueComposite($closeChain = false)` |
| `PRIMARY KEY` | `primaryComposite($closeChain = false)` |
| `FOREIGN KEY` | `referencesComposite($column, $closeChain = false, $table = "table", $onDelete = "no action", $onUpdate = "no action")` |

> Note: only the parameters (`$table`, `$onDelete`, `$onUpdate`) of the closing `referencesComposite()` call are considered

## Managing existing columns

After a table has been created in the database you can modify tables and rerun the migration script:

```patch
- $table->string("username");
+ $table->string("username")->notNullable()->unique();
+ $table->string("email")->notNullable()->unique();
- $table->string("name");
register_table($table);
```

The migration script will see that column `username` changed, column `name` was dropped and a new column `email` has been added:

```shell
> php database/master.php migrate # I see what you did
```

## Limitations and recommendations

- It is not possible to define composite keys
- Changing a column name will result in a drop-create instruction, all entries of the column will be lost, so choose the name wisely!
- To use the `Model` class (specifically to create new instances with `Model::save()` method) an auto increment primary key is required

[The Db class >](https://github.com/snoophp/framework/wiki/The-Db-class)