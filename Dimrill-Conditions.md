# Generalities


## Using variables

## Using variables

In a Dimrill condition the 3 following variables are accessible in a policy scope:

`req` Which should contain the request sent to the server.
`user` Which should contain the data related to the user for which a resource acces is to be authentified.
`context` Thru which the implementation can pass along some context to help authentify the request, context can be anything from a DB document to a custom object.

All variables passed to Dimrill **MUST BE JS objects** with named and accesible properties.

Variables can then be accessed in a statement using the following syntax, similarly to ES6 templates string:

`${variable:property}`

Sub-properties can be accesed using the standard dot notation.