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
_I strongly recommend using git to manage your projects._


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






# The Template system



