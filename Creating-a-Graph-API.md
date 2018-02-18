[Index](https://github.com/snoophp/framework/wiki) >
[Model & Database](https://github.com/snoophp/framework/wiki/Model-&-Database) >
Creating a Graph API

The `Node` class allows the creation of a Graph API interface similar to [Facebook Graph API](https://developers.facebook.com/docs/graph-api/)'s interface.

## The idea

A **Graph** is a set of **Nodes** connected between them by relationships, that we call **Edges**. For example two User nodes may be connected by the "friends" edge.

"Graph edges" are built on top of "database relationships" (one-to-one, one-to-many, ecc.): the "friend" edge actually involves multiple relationships (two connections from `relationship` table to `user` table). However, the `Model` class lacks the tools to automate the process of "resolving this connections" (i.e. aggregating the information in the source Model).

### An example

Let's say that I want to retrieve the friends of a certain user, and for each of them the relationship between them and the authenticated user. We could define a specific route `/user/{id}/friends`.

Then we also want to retrieve all the posts of the friends of a certain user. We have the option to create a different route, for example `/user/{id}/friends/achievements`, or add this information to the previously defined route.

However this is not a very flexible solution

## Using Nodes

**Nodes** are special type of Models. Nodes are "connected" together via **Edges**.

We use `Node::expand($edges)` to expand (or follow) certain edges of a node:

```php
$user = User::find(1);
$user->expand("friends|relationship"); // Expand the "friends" and "relationship" edges
```

An Edge can connect a Node with another single Node or with multiple Nodes (a Collection of Nodes)

### Defining Node edges

To define a new edge, simply create a method in the class with the name `e_<edge_name>`:

```php
// User Node
public function e_friends() { ... }
public function e_relationship() { ... }
```

Edge methods don't take any argument and return any type of information. This information will be available as a property of the `User` object.

### Subedges

It is possible to have nested edges:

```php
$user->expand("relationship|friends(relationship)"); // "relationship" is a subedge of "friends"
```

If the data returned by an edge is a `Node` or a Collection of `Node`s, the `expand()` method will try to recursively expand it using subedges: for example edge "friends" returns a Collection of `User` Nodes. In the example above, the edge "relationship" of each friend will be expanded as well.

## An example

We can use Nodes to define flexible queries:

```php
$router->get("/user/{id}", function($request, $args) {
	
	$user = User::find($args["id"]);
	$user->expand($request->input("edges"));
	return Response::json($user);
});
```

This simple route accepts a parameter `edges` that is passed to the `expand()` method:

```http
GET /user/1?edges=relationship|friends(relationship)
```

[The Curl class >](https://github.com/snoophp/framework/wiki/The-Curl-class)