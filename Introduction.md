# Base concepts

The project has 3 main parts:
* The Routing system handles requests
* The ORM system provides interface to MySQL database
* The HTML formatting system (aka Template system)
_It should remind you of MVC._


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





# The Template system



