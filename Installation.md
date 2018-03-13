[Index](https://github.com/snoophp/framework/wiki) > Installation

SnooPHP is available as a project on [Packagist](https://packagist.org/packages/snoophp/snoophp)

## Installation

To create a new project based on SnooPHP template, run the `create-project` composer command:

```shell
> composer create-project snoophp/snoophp <project-dir>
```

> [Composer](https://getcomposer.org/) is a package manager for PHP

### Manual installation

Alternatively you can clone the project repository and run the `update` command to install dependencies:

```shell
> git clone https://github.com/snoophp/snoophp.git <project-dir>
> cd <project-dir>
> composer update
```

### Extending the project using composer

You can of course use composer to install  any third-party library you need to develop your web application. You can do this with the `require` command:

```shell
> cd <project-dir>
> composer require snoophp/session
```

## Project setup

The project structure:

```
app
config
database
logs
public
test
vendor
views
```

- the `app` folder contains your php code
- the `config` folder contains configuration files and http routes
- the `database` folder contains migration script and schema definitions
- the `logs` folder should contain apache log files and any user-generated log
- the `public` folder contains the public content of the application and its the root directory of the apache server
- the `test` folder contains test code
- the `vendor` folder contains composer libraries
- the `views` folder contains view files

The `config` folder contains by default the database configuration file `database.php` and the environment configuration file `env.php`

### Setting up the database

By default, the master connection is disabled. To enable it, uncomment and set the right connection properties:

```
$dbConfig = [
	"master"	=> [
		"host"		=> "<database_ip>",
		"schema"	=> "<schema_name>",
		"username"	=> "<username>",
		"password"	=> "<password>"
	]
];
```

[HTTP routing >](https://github.com/snoophp/framework/wiki/HTTP-routing)