# Base concepts

The project has 3 main parts:
* The Routing system handles requests
* The ORM system provides interface to MySQL database
* The HTML formatting system (aka Template system)
_It should remind you of MVC._


## Naming files and using namespaces
The framework resides inside the `\Core` namespace.
The directory structure for classes that would be autoloaded
<sub>_(strongly recommended for all classes)_</sub> should follow
the `\(<Namespace>\)*<Class Name>.php` format. (case sensitive)

Therefore creating a project begins with:
    git init
    git submodule add https://github.com/AstralShadow/PHPFramework.git Core
_I strongly recommend using git (or similar) to manage your projects._



# The Routing system

The routing system parses the accessed URL and HTTP method
and picks how to handle the request.

"Handling a request" consists of passing a Request object to the
proper handler. Handlers are static methods contained in Modules
<sub>_(a fancy name for classes)_</sub>
and have attributes that tell the Routing system when to pick them.

An example of a module would be:

    // A bunch of use statements omitted

    class Home
    {
        #[GET]
        public static function index()
        {
            // Handles requests to root path

            // Do something and return a RequestResponse
        }

        #[GET("/app")]
        #[GET("/app/{id}")]
        public static function myAppFunction(Request $req)
        {
            // Handles requests to /app and /app/<id>

            // Use req to access more data about the request
            //  such as the value of id in the path
            if($req->var("id") != null) {
                // You can use $req->id, but it will
                //  throw an exception when processing "/app"
                // Accessing trough var() returns null instead
                $req->id;
            }

            // Return a RequestResponse
        }

        #[Fallback]
        public static function notFound()
        {
            return new ApiResponse(404);
        }
    }


Further descriptions about the Routing system can be found in
 * [[Routers]]
 * [[Module Annotations]]
 * [[The Request Class]]
 * [[The RequestResponse Classes]]



# The ORM system

> Object–relational mapping (ORM, O/RM, and O/R mapping tool) in
> computer science is a programming technique for converting data
> between a relational database and the heap of an object-oriented
> programming language. This creates, in effect, a virtual object
> database that can be used from within the programming language.
<sub>[Wikipedia](https://en.wikipedia.org/wiki/Object%E2%80%93relational_mapping)</sub>

The ORM system handles objects that map to database entries.
These objects are defined using classes that inherit from
`Core\Entity` and are currently referred to as "models".
A model represets a single table in the database.
<sub>_(or rather a view over it)_</sub>


## Table names and primary keys
Models have to be described using the `Core\Attributes\Table`
attribute, which takes the table name in the database as first and
only argument, and `Core\Attributes\PrimaryKey`, which takes one or
more string arguments - the names of the columns used as primary keys.
_Currently every table has to have at least one primary key column because
object storage and all non-search queries operate with primary keys._


## Data fields
Models contain public (or protected) fields for every column in the
table they represent. Private fields are not accessed by
`Core\Entity` and can be used to store state that would get
destroyed at the end of the current request.
Be careful when storing state in private fields, as the constructor
is not called when fetching an entry.

Supported data types for mapped fields are int, string, float,
`\DateTime` and any model that has a single id field.
In case a model is used the database stores the value of the id
and has the same data type as the id of the referenced model.

Currently referencing a model with composite primary key is not
implemented. You can store the primary keys instead and
access the objects by calling `Model::get(...$key_values)`.


## Model logic
Any specific operations with model data should be implemented as a
method. This way one can store both data and logic together.


## Creating objects / Inserting data
Inserting a new database entry happens when constructing an object.
If data initialization is required the model constructor has to
explictly call `parent::__construct()` after populating all needed fields.


## Modifying objects
The public method `save()` saves any changes in the data fields.
One has to call it after modifying an object to store the
modifications.

_Calling the parent::__constructor() after initializing the data
fields saves a call to save(), as the data is being sent with the
create query. You can also use a call to save instead, for example,
if you need to know an auto_increment primary key to finish object
creation._


## Reloading objects
Once fetched from database _(including after being created)_,
objects are cached. In general this is good, because it removes
unneeded queries, but in some cases (such as SSE) reloading is
necessary.

The cache is not reloaded automatically as in most cases the
lifetime of the PHP script handling this request is so short
that it doesn't really matter.

To update an object call `$object->load();`.


## Deleting objects
The `Core\Entity` class provides a static `delete` method which
takes either an instance of the model or all id-s of the
entry being deleted.

_In practices some developers prefer marking an entry as deleted
instead of deleting it. This allows for deleted data to be restored.
On the other side, it leads to increased storage costs, so you
should prepare a system that cleans up old deleted entries if you
decide to not delete entries._


## Searching objects
The `Core\Entity` class provides a static `find(array $conditions)`
method to every Model. The `$conditions` argument is a named array
containing `"field_name" => value` pairs. Querying with `[]`
returns all entries in the database.

**Currently the find method fetches all columns of the matched
entries and uses them to populate all uncached objects. This will
be fixed, but for now refrain from using unneeded calls to find()**


## Traceable fields (One-to-Many)
For easier work with One-to-Many relations the attribute
`Core\Attributes\Traceable` was introduced.
This attribute can be set only for fields of type that inherits
from `Core\Entity`. The type of the field will be referred to as
`T1` and the type of the model which contains the `Traceable`
attribute will be referred to as `T2`

The `Traceable` attribute takes a name of a method that will be
dynamically added to T1 by the `Core\Entity` class. _(Make sure it
does not collide with any existing or dymanically added method.)_

The added method can be used to find all elements of T2 which point
to T1 with the field described by the `Traceable` attribute.
This method can take the same arguments as find(), effectively
allowing to search within all objects of T2 referencing T1.

**It is important to note that this functionality requires both
models T1 and T2 to have been loaded.**
As this proves to be an issue and a drawback, the
`Core\Attributes\TraceLazyLoad` was introduced.

The `TraceLazyLoad` attribute can be added to T1. It takes 2
attributes:
    * The full name of the model that provides the method (T2)
    * The name of the provided method
When one of the methods described with `TraceLazyLoad` gets called,
the system will automatically load the T2 class if not loaded yet.


## Limitation notes

Currently the ORM system supports only part of the MySQL syntax.
It is being developed on as-needed basis, so i haven't added
features i haven't needed. That being said, it should be sufficient
for all common tasks.

Database managment (creation and modification of database tables)
has to be done manually. I strongly recommend storing all of your
database modifications as `number_name_date.sql` somewhere in your
application repository. The same applies for database creation files.

> TODO Provide a few scripts to automatically apply migrations.


## Example

> TODO Provide a sufficient minimalistic examples.

Until i get this done, you can check some of the projects
in the example projects list in README.md



# The Template system



