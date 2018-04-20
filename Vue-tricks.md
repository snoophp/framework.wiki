[Index](https://github.com/snoophp/framework/wiki) >
[Working with views](https://github.com/snoophp/framework/wiki/Working-with-views) >
Vue tricks

## To Vuex ...

Wait ... I've never used **Vuex**, I'll cover it later

## .. or not to Vuex

Anyway, Vuex offers **centralized state management** for Vue, which is a fancy way to say *"a way to share a single state between instance and components"*.

This is necessary when many components need to access or modify the same information (i.e. read or write the state).

However, if we use vue in an old-fashioned html-javascript way, we have another method to achieve this, which is a lot easier and in my opinion it's not bad, at least for smaller projects.

If you declare a global variable like this:

```javascript
/** Store user session info */
const session = {
	active: true,
	user: {
		username: "charlie",
		...
	},
	...
}
```

Then you can simply reference it in your instance/component `data`:

```javascript
data() {

	return {
		session,
		...
	}
},
methods:
...
```

And guess what? changes to `this.session` inside a component method affect all components!

## Event bus

WIP

[Using webhooks >](https://github.com/snoophp/framework/wiki/Using-webhooks)