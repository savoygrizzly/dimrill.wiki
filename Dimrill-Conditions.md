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

- **StringStrictlyEquals**
  Compares two strings (case sensitive, hard equality), JS equivalent: `String(leftOperator) === String(rightOperator)`

- **StringEquals**
  Compares two strings, JS equivalent: `String(leftOperator) == String(rightOperator)`

- **StringStrictlyNotEquals**
  Compares two strings (case sensitive, hard equality), JS equivalent: `String(leftOperator) !== String(rightOperator)`

- **StringNotEquals**
  Compares two strings (soft), JS equivalent: `String(leftOperator) != String(rightOperator)`

- **NumericEquals**
  Compares two Numbers, JS equivalent: `Number(leftOperator) === Number(rightOperator)`

- **NumericNotEquals**
  Compares two Numbers, JS equivalent: `Number(leftOperator) !== Number(rightOperator)`

- **NumericLessThan**
  Operators must be Numeric values, check wether the left operator is smaller than the right operator, JS equivalent: `Number(leftOperator) < Number(rightOperator)`

- **NumericLessThanEquals**
  Operators must be Numeric values, check wether the left operator is smaller or equal to the right operator, JS equivalent: `Number(leftOperator) <= Number(rightOperator)`

- **NumericGreaterThan**
  Operators must be Numeric values, check wether the left operator is superior to the right operator, JS equivalent: `Number(leftOperator) > Number(rightOperator)`

- **NumericGreaterThanEquals**
  Operators must be Numeric values, check wether the left operator is superior or equal to the right operator, JS equivalent: `Number(leftOperator) >= Number(rightOperator)`

- **DateEquals**
  Operators must be instances of `Date`, check wether the left operator is equal to the right operator, JS equivalent: `leftOperator.getTime() === rightOperator.getTime()`

- **DateNotEquals**
  Operators must be instances of `Date`, check wether the left operator is different from the right operator, JS equivalent: `leftOperator.getTime() !== rightOperator.getTime()`

- **DateLessThan**
  Operators must be instances of `Date`, check wether the left operator is smaller than the right operator, JS equivalent: `leftOperator.getTime() < rightOperator.getTime()`

- **DateLessThanEquals**
  Operators must be instances of `Date`, check wether the left operator is smaller or equal to the right operator, JS equivalent: `leftOperator.getTime() <= rightOperator.getTime()`

- **DateGreaterThan**
  Operators must be instances of `Date`, check wether the left operator is greater than the right operator, JS equivalent: `leftOperator.getTime() > rightOperator.getTime()`

- **DateGreaterThanEquals**
  Operators must be instances of `Date`, check wether the left operator is greater or equal to the right operator, JS equivalent: `leftOperator.getTime() >= rightOperator.getTime()`

- **Bool**
  Compares two booleans, JS equivalent: `Boolean(leftOperator) === Boolean(rightOperator)`

- **InArray**
  Check wether left operator (Array) includes the right operator (Any), JS equivalent: `Array(leftOperator).includes(rightOperator)`
