The request object _(commonly named `$req`)_
is a special object passed to the selected
request handler.

It serves as storage for variables related to the
current HTTP request, such as the request method,
the processed uri path and the variables extracted from it.


# Modifying the stored data

The request object is not used by the framework after
the request handler is invoked. Any modification to the data
contained inside is permitted.

Having write access on the data inside the request object
allows request handlers to invoke other request handlers
when needed.

A practical example would be having a user interface
handler invoke the corresponding API interface handler for the
selected action (i.e. user registration).
This allows for implemeting and storing all of the application
logic inside the API section of the application and reusing it from
the user interface section.

