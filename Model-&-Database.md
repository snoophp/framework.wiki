## Support

The current version of SnooPHP is specifically designed to work with MySQL. Since SnooPHP uses PDO under the hood, other SQL DBMS can be easily supported (list of [available PDO drivers](http://php.net/manual/en/pdo.drivers.php)). However this may require changes in the `Db` and `Model` class, in the `database.php` config and in the `Table` class (to handle migrations).

The following documentation refers to MySQL only

[Database setup >](https://github.com/snoophp/framework/wiki/Database-setup)