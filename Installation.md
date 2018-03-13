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

WIP