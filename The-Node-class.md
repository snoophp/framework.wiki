[Index](https://github.com/snoophp/framework/wiki) >
[Model & Database](https://github.com/snoophp/framework/wiki/Model-&-Database) >
The Node class

A **Node** is a special type of Model that exploits the relationship between Models.

The idea is that Nodes have atomic properties (numbers, strings, booleans, ...) and connections with other nodes. This connections are called **Edges**, and usually are found in the form of foreign keys (id of the arriving node).

Nodes and connections compose the **Graph**.

> Note: this concept was inspired by [Facebook Graph API](https://developers.facebook.com/docs/graph-api/)

## Expanding a Node

The operation we can perform on a Node his **expanding it**. Expanding a Node means following its edges - its connections - and aggregate the Nodes at the end of this connection to it.
For example, on the Node `User` we can follow the edge `friends` and aggregate a list of friends to the original `User` Node:

```json
"result": {
"username": "snoopy",
"email": "snoopy@snoophp.com",
"..."
"friends": [{
    "username": "charlie_b",
    "..."
```

However we are not limited to only one level. For instance we can further expand the friends edge - each single friend - and expand the `achievements` edge to get a list of achievements that will be aggregated to each friend node.

This is achieved by overriding the `Node::expand()` function, and defining the edges to be expanded.

```php
// Aggregate a list of friends
// then aggragate a list of achievements to each friend
$user->expand([
    "friends" => [
        "achievements" => []
    ]
]);
```

So the Node class is actually just an interface with an ace in the hole ...

## Using the parser

The concept of a Graph API is really amazing. The idea is that after requesting a specific node, you can expand the edges and retrieve other informations from the Graph.

The Node class has a static method `Node::parseEdgesString()` that can parse a string into an array that can be fed to the `expand()` method. The string must follow this syntax:

```
<string>     -> <edge_group>(|<edge_group>)*
<edge_group> -> <edge>['('<edge_group>')']

// Examples
friends(achievements)|achievements // Expand achievements and list of friends with relative achievements
friends(friends|achievements) // Expand list of friends, then expand list of friends and achievements for each 1st-level friend
```

In the example below, the `User` Node defines two edges, `friends` and `relationship`:

```php
public function expand($edges)
{
	$edges = is_array($edges) ? $edges : static::parseEdgesString($edges); // Parse if not array
	if ($edges === false) return $this; // False if parsing failed

	// Relationship
	if (isset($edges["relationship"])) $this->relationship = Relationship::between(Auth::user(), $this);

	// Friends
	if (isset($edges["friends"]))
	{
		$friends = $this->friends();
		$friends->each(function(&$user) use($edges) {

			$user->expand($edges["friends"]); // Expand subedges; note that $edges["friends"] could be empty
		});
		$this->friends = $friends->array();
	}

	return $this;
}
```

Now I can create a user endpoint that accepts an `edges` parameter like this:

```http
GET /user/<id>?edges=friends(relationship)|relationship
```

The `edges` parameter is passed to the `expand()` method and the returned json will have all the informations requested

## To be done

In the future the `expand()` will probably be deprecated in favor of a different approach.

[The Curl class >](https://github.com/snoophp/framework/wiki/The-Curl-class)