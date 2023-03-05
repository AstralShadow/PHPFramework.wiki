The `Router` class has one important member function.
That is `add(string $moduleName, string $uri = "/")`.
* `$moduleName` is the full name of the module class handling the
request.
* `$uri` is the path where said module operates.


# Variable names

Paths can contain named variables. This way one can handle a group
of paths with a single request handler, accessing a part of the
path by name from the request object.

An example would be handling a path such as `/user/{id}` and
reading the requested id from `$req->id` or `$req->var("id")`.


# Determining the call order of module methods

There are three types of module methods that can get called from
the Routing system. These are `StartUp` methods, normal request
handlers and `Fallback` request handlers and are described in
detail in [[Module Annotations]].

**There can be multiple modules handling the same or nested paths,
but there should not be two request handlers handling the same path
with the same HTTP method or two fallback request handlers handling
the same path.**

The Routing object _currently_ finds all of these methods in
modules provided to it and maps them in a tree.

When the framework is started this tree is traversed according to
the path processed and stored inside the the request object.

Nodes that represent values are preferred over nodes that represent
named path variables.

Any startup methods found on the way get called.

Once the desired path is reached if there is a request handler
which matches the HTTP request method it gets called, the
returned request response gets processed and presented to the user.

If there is no matching request handler, the system checks for a
fallback request handler. If none is found, the parent of the
current node is checked and so on.

When a fallback request handler is found, it gets invoked and the
returned request response gets processed and presented to the user.

If there is no fallback request handler found and we have reached
the root of the path tree an Exception is thrown.

_Note: Variable names are determined when a method gets called
rather than when the path tree is traversed._


# Tricks

You don't have to define the routing tree in the same way for
the whole application.

Rather, you should define only the sections
that make sense for the current permissions of the requesting user
(or anything that can be used to limit the tree).

For example, you can access the current user's permissions and
construct the routing tree based on them, leaving modules out or
replacing them with something appropriate.

This way the routing system will not load every module in the
project for every request, and you won't have to check if the user
accessing the request handler has permission to do so.


# Planned Features

 * Nesting routers (such as `add(Router $router, string $uri = "/")`)
 * Loading routers and modules on demand

