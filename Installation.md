[Index](https://github.com/snoophp/framework/wiki) > Installation

SnooPHP and the SnooPHP framework are available on [Packagist](https://packagist.org/packages/snoophp/snoophp)

![Framework version](https://camo.githubusercontent.com/03667cdd86d361708b83d9b6c9702421ea9fb165/68747470733a2f2f696d672e736869656c64732e696f2f7061636b61676973742f762f736e6f6f7068702f6672616d65776f726b2e7376673f7374796c653d666f722d7468652d6261646765)

## Installation

To create a new project, run the `create-project` *Composer* command:

```shell
> composer create-project snoophp/snoophp <project-dir>
```

> *[Composer](https://getcomposer.org/)* is an awesome package manager for PHP

### Manual installation

Alternatively you can clone the project repository and run the `update` command to install dependencies:

```shell
> git clone https://github.com/snoophp/snoophp.git <project-dir>
> cd <project-dir>
> composer update
```

### Extending the project using composer

You can use Composer to install third-party libraries, using the `require` command:

```shell
> cd <project-dir>
> composer require snoophp/session
```

> Check out other [SnooPHP libraries](https://packagist.org/packages/snoophp)

## Project setup

Your project should look like this:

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