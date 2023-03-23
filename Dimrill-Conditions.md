# Generalities

Dimrill's conditions allow for a statement to be validated or not depending on a defined condition.
Conditions can also yield a query object to be returned and used later on a database query for example. 
If a condition **only** returns a query and does not validate input it will always be declared as `valid`. 
Otherwise the condition will return `valid` depending on it's operators result.

## Declaration

A condition is declared as follow:

```
Condition: {
  "<operator1>:<operator2>:<operator3>": {
    "<operand1>": <operand1>,
  },
```

**All operators are case sensitive.**

The operator `ToContext` will not validated the operands it is given. Instead it will return a DB query string or object based on the adapter Dimrill has been initialised with (see [Adapters](https://github.com/sosickstudio/dimrill/wiki/Adapters/)).

The operators `AnyValue` and `EveryValue` are respectively the logical operators `OR` and `AND`. By default any condition with multiple operands and no logical operators passed is considered to bear the `AND` logical operator.

Operators can be joined together using `:`, to a maximum of 3 stacked operators.

## Using variables

In a Dimrill condition the 3 following variables are accessible in a policy scope:

`req` Which should contain the request sent to the server.
`user` Which should contain the data related to the user for which a resource acces is to be authentified.
`context` Thru which the implementation can pass along some context to help authentify the request, context can be anything from a DB document to a custom object.

All variables passed to Dimrill **MUST BE JS objects** with named and accesible properties.

Variables can then be accessed in a statement using the following syntax, similarly to ES6 templates string:

`${variable:property}`

Sub-properties can be accesed using the standard dot notation.

#Operators

Dimirill supports the following operators:
    - `StringStrictlyEquals` Compares to strings (case sensitive) JS equivalent: `===`
    - `StringEquals` Compares to strings JS equivalent: `==`