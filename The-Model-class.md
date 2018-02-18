[Index](https://github.com/snoophp/framework/wiki) >
[Model & Database](https://github.com/snoophp/framework/wiki/Model-&-Database) >
The Model class

Most of the times you won't need to use the `Db` class. You will use instead the `Model` class, which provides a very intuitive and elegant interface to work with the database, very similar to [Laravel's Eloquent](https://laravel.com/docs/5.0/eloquent).

## Extending the Model

To use the Model class we must **extend** it with our database entities. I'll explain how to use its methods using an extremly simplified "social network application" as example. Our model will consist of:

- a `User` class
- a `Post` class
- a `Like` class

> Note: with the word _Model_ we may refer to single classes/entities as well as to the entire model of the application (much like the model in the MVC pattern)

Each Model has a unique association with a table in the database. The convention is:

```php
$table = strtolower(<class_name>)."s";
// User -> users
// Post -> posts
```

So for example the `User` model is associated to the table `users`, `Post` to `posts` and `Like` to `likes`.

The `Model` class also expects each entity to have an incrementing primary key, which *by default* is named `id`. Using the `Model` class without it precludes the use of some methods like `Model::save()`.

> If you are designing a database from scratch it is recommended that you stick with the naming conventions

For the sake of this tutorial we'll assume to have this tables in the database:

- `users(id, username, email, password)` the list of users
- `posts(number, user_id, content, created_at)` the list of posts
- `interactions(id, user_id, post_id)` interaction between a user and a post (like)

The code below defines a `Model::User` class that extends `SnooPHP\Model\Model` class:

```php
<?php

namespace Model;

use SnooPHP\Model\Model;

class User extends Model
{}
```

This is sufficient to start working with `users` table.

The `Post` entity requires to override the default id column name:

```php
<?php

namespace Model;

use SnooPHP\Model\Model;

class Post extends Model
{
	/** Name of id column */
	protected static $idColumn = "number";
}
```

The `Like` entity instead requires to override the `Model::tableName()` method:

```php
<?php

namespace Model;

use SnooPHP\Model\Model;

class Like extends Model
{
	/** Return the associated table name */
	public static function tableName() { return "interactions"; }
}
```

## Selecting and finding entities

Let's create a route to retrieve informations about a specific user:

```php
<?php
// config/web.php

...

$router->get("/user/{id}", function($request, $args) {

	// Retrieve user
});
```

to retrieve a specific instance we can use `Model::find()` method.

```php
// Retrieve user
$user = User::find($args["id"]);
```

By default the query is on the id column (the one defined in the Model, not the one named `id`). You can specify a different column with a second parameter. For example it may be simpler to retrieve the user by username:

```php
$router->get("/user/{username}", function($request, $args) {

	// Retrieve user
	$user = User::find($args["username"], "username");
});
```

We can create a similar route for posts:

```php
// Get post by id
$router->get("/post/{id}", function($request, $args) {

	// Retrieve post
	$post = Post::find($args["id"]);
	return Response::json($post);
});
```

> Note that `find` returns one result or `null` if no matching instance is found (`false` if execution failed). If you use `find` on a non-unique column only the first result will be returned. This may be the wanted behaviour.

However we are not limited to the `find` method. We can use `Model::select()` to create more complex queries. For example let's create a route to retrieve the recent posts of a user:

```php
$router->get("user/{id}/recent-posts", function($request, $args) {

	$posts = Post::select("where P.user_id = :userId and created_at > now() - interval 7 day", ["userId" => $args["id"]]);
	return Response::json($posts);
});
```

`select()` returns a **Collection** of models (empty if none found) or `false` if execution failed. Like `Db::query()` method it is possible to specify an array of parameters that will be bound to the query statement upon execution.

> We'll see the `Collection` class later

## Exploiting model relationships

In our model there are three relationships:

- each post has an owner (the user that created it)
- each interaction references a post
- each interaction is made by a user

Instead of using `Model::select()` we can use specific methods like `Model::has()`, `Model::hasMany()` and `Model::belongsTo()` (this methods have the same names of Laravel's Eloquent methods on purpose)

### One to one

`Model::has()` performs a join between the current model and the specified one and returns one result:

```php
$user = User::find(1);
$firstPost = $user->has("Model\Post");
```

By default the join is `<t1>.id = <t2>.<t1_class_name_lowercase>_id`. So for example `users.id = posts.user_id`

> As with `find()` we can specify a different reference column to use instead of `<t1_class_name_lowercase>_id`

### One to one inverse

To retrieve the owner of the post we can use `Model::belongsTo()`

```php
$user = Post::find(1)->belongsTo("Model\User");
```

The same rules of one to one apply.

> Note: `belongsTo()` is also used for one-to-many inverse relationship

### One to many

`Model::hasMany()` works like `has()` but returns a Collection. The following code extracts all the posts of user with `id = 1`:

```php
$posts = User::find(1)->hasMany("Model\Post");
```

The same rules of one to one apply.

> `hasMany()` allows you to refine the query by appending additional conditions (in form of SQL queries) as third parameter

## Adding functionalities to the model

Model classes can be "decorated" with custom methods. For example we can create methods to easily handle the relationships:

```php
$user->posts(); // Return all posts of this user
$post->owner(); // Return the owner of the post
$post->likes(); // Return all likes of this post
$post->liked($user); // Return true if user has liked this post
// And so on
```

This is as simple as defining the method in the Model class.

### Accessing model properties

Right now we've seen how to query the database, however we've never actually used the models we retrieved. All methods we've seen until now return a `Model` instance(s) (of the appropriate class of course) populated with the values from the database.

Properties can be accessed using the arrow operator:

```php
echo User::find(1)->username;
$post_creation_time = Post::find(1)->created_at;
```

We can of course call our custom methods:

```php
User::find(1)->posts();
```

Properties can be modified, but changes are **not** reflected in the database (unless explictly saved as we'll se next).

### Creating methods for our models

Let's create the `Post::liked()` method:

```php
use SnooPHP\Model\Model;
use Model\User;
use Model\Like;

...

	/** Name of id column */
	protected static $idColumn = "number";

	/** Return true if user liked this post */
	public function liked(User $user)
	{
		return !Like::select("where post_id = :postId and user_id = :userId", [
			"postId" => $this->id, // This post id
			"userId" => $user->id
		])->empty(); // Return true if a Collection is empty
	}
}
```

Now we can simply call this method to know if a user liked the post.

## Saving in database

Saving in database means either inserting a new instance or updating an existing one. Both are achieved with the `Model::save()` method.

### Creating a new instance

To insert a new tuple in the database, create a new instance of the desired class, assign the properties and call `save()`:

```php
$user = new User();
$user->username = "charlie";
$user->email = "charlie.brown@snoophp.com";
$user->password = "qwerty";
$user->save();
```

It is also possible to pass an associative array to the constructor of the model with the inital properties. To demonstrate it let's create a route to register new users:

```php
$router->post("/register", function($request) {

	$user = new User([
		"username"	=> $request->input("username"),
		"email"		=> $request->input("email"),
		"password"	=> $request->input("password")
	]);
	if ($user = $user->save())
	{
		// User created
		return Response::json($user);
	}
	// User creation failed :(
	Response::abort(500);
});
```

If insertion failed for any reason, `save()` returns `false`, otherwise the model (with the incremented id) is returned.

### Updating an existing instance

To update an instance, simply change its properties and call `save()` again.

For example, the following routes allows a user to edit a post he already created:

```php
$router->put("/post/{id}", function($request, $args) {

	$user = User::find(1); // Authenticated user
	$post = Post::find($args["id"]);
	if (!$post) Response::abort(404); // post not found
	if ($post->user_id !== $user->id) Response::abort(403); // User unauthorized
	
	$post->content = $request->input("content");
	if ($post = $post->save())
	{
		// Post udpated
		return Response::json($post);
	}
	Response::abort(500);
});
```

> What allows `save()` to differentiate insertion and update is the presence of the id column: created instances don't have the id column

## Deleting

To delete a specific instance, call `Model::delete()` on the instance:

```php
User::find(1)->delete(); // Goodbay user 1
```

It is also possible to run a delete on the entire table with a `WHERE` condition using `Model::deleteWhere()`:

```php
User::deleteWhere("id > 1");
```

And finally `Model::purge()` will truncate the table:

```php
User::purge();
```

## Value casting

By default values retrieved from database are stored as strings, with the exception of the id column which is stored as an integer. To automatically cast values you can change the ` $casts` property of each model:

```php
protected $casts = [
	"id"		=> "int",
	"post_id"	=> "int",
	"user_id"	=> "int"
];
```

here's a [list of allowed types](http://php.net/manual/en/function.settype.php).

### Json

To automatically decode/encode a json column you can add the column name to the `$jsons` array:

```php
protected $jsons = ["some_json_column"];
```

## Working with Collections

Some methods like `Model::select()` and `Model::hasMany()` return a **Collection of Models**.

`Collection` is a class that offers a few methods to work with arrays of models:

- `Collection::__construct($models)` creates a new Collection with the specified array of Models
- `Collection::array()` returns the array of Models
- `Collection::size()` and `Collection::num()` return the size of the Collection (they are identical)
- `Collection::empty()` returns `true` if the Collection is empty, `false` otherwise
- `Collection::get($i)` returns i-th Model (if `0 <= i < size`, `null` otherwise)
- `Collection::first()` and `Collection::last` return first and last Model respectively
- `Collection::find($criteria)` returns the first Model that matches the criteria, which can either be a Model (each property must match) or a callable that should return true when the Model matches the criteria

The following methods can be used to alter the Models or the Collection itself:

- `Collection::each($iterator)` accepts a callable `$iterator` and calls it on each Model of the Collection. Models are passed by reference so that they can be modified. In the callable return `true` to skip iteration and `false` to break loop
- `Collection::append($collection)` appends `$collection` at the end of current Collection

Here's an example of `each()` applied to a Collection of `User`:

```php
$users = User::select();
// Hide password
$users->each(function(&$user) { unset($user->password); });
return Response::json($users); // Respons::json() automatically calls ->array()
```

[Creating a Graph API >](https://github.com/snoophp/framework/wiki/Creating-a-Graph-API)