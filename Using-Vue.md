

[Index](https://github.com/snoophp/framework/wiki) >
[Working with views](https://github.com/snoophp/framework/wiki/Working-with-views) >
Using Vue

SnooPHP comes with a built-in **Vue integration system**.

> For more info about [Vue.js](https://vuejs.org) visit the website

## Vue document

Vue can be installed by simply embedding it in the page head:

```html
<!-- page.php -->
<head>
	...
	<script type="text/javascript" src="https://cdn.jsdelivr.net/npm/vue@2.5.16/dist/vue.js"></script>
</head>
```

The SnooPHP Vue parser expects a single script block, containing the Vue instance declaration:

```html
<div id="app"> ... </div>

<script>
// Vue instance
const app = new Vue({ el: "#app", ... });
</script>
```

Styles can make use of different preprocessors like [SCSS](), [LESS]() and [Stylus]():

```html
<style lang="stylus">
/* Stylus code */
</style>

<style lang="less">
/* Less code */
</style>

<style>
/* Plain css */
</style>
```

> Multiple style blocks with different css preprocessors on a single page are allowed

An example of a Vue document:

```html
<!DOCTYPE html>
<html>
	<head>
		<meta charset="utf-8" />
		<meta http-equiv="X-UA-Compatible" content="IE=edge">
		<meta name="viewport" content="width=device-width,initial-scale=1,user-scalable=0">
		<title>Example</title>
		
		<!-- SCRIPT -->
		<script type="text/javascript" src="https://cdn.jsdelivr.net/npm/vue@2.5.13/dist/vue.js" defer></script>
	</head>
	
	<body>
		<div id="app">
			...
		</div>
	</body>
	
	<script>
		// Use Snue
		Vue.use(Snue);

		/* Vue Model */
		const app = new Vue({
			el: "#app",
			data() {

				return { ... }
			},
		});
	</script>
	
	<style lang="stylus">
	html
	body
		margin: 0;
		padding: 0;
	</style>
</html>
```

## Components

Vue components are modular pieces that can be reused in different pages.

Components are defined in separate files with the extension `.vue.php`.

A components is made up by three parts:

- **template**: the html injected in the page when the component is mounted
- **script**: the logic of the component
- **style**: one or more style blocks

The script of a component should *globally register* (or globally define) the component like this:

```javascript
Vue.component("my-comp", { ... });
```

Component's style blocks, in addition to preprocessor, can also be defined with the **scoped** keyword, that will constraint them inside the component boundaries:

```html
<style lang="stylus" scoped>
/** Only affects paragraphs defined in this component template */
p
	font-size: 1.5em
	color: indianred
</style>
```

## Including components

To include a component it must be registered (on the server-side) to the Vue document:

```php
<style lang="styus">
</style>

<?php
vueComponent("@/my-comp");
?>
```

You can use the `@` to refer to the `view/component` directory.: it is recommended that you store components inside of it.

## Returning a Vue document

You can use `Response::vue($file, $args = [], $request = null)` method to return a Vue document to the request:

```php
$router->get("/example/{var}", function($request, $args) {

	return Response::vue("example", $args);
});
```

## Settings

Currently, SnooPHP doesn't offer much flexibility.

The SnooPHP parser registers any component found in the document (also components nested inside other components), then parses the template, script and style blocks and stores them into two temporary files `example.js` and `example.css`, which are linked in the returned document.

By default, script and template blocks are always parsed, whereas, in production mode (set `"env" => "production"` in the environment variables), if the `.css` file is already present style blocks are not recomputed.

> Keep in mind that computing scoped styles is a particular heavy duty

[Vue tricks >](https://github.com/snoophp/framework/wiki/Vue-tricks)