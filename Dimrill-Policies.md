# Policies guidelines

Dimrill policies are objects, each policy must contain a `Statement` which is an array of objects.
Each objects in a `Statement` must contain an `Effect` property, for which the value is either `Allow` or `Disallow`, and at least one `Action` or `Ressource` property. Both must bear an Array as value.

A Statement can also have a `Condition` property to describe a certain condition that must be met or a certain query that has to be returned should the Statement be matched, see [Conditions](https://github.com/sosickstudio/dimrill/wiki/Dimrill-Condtions/).

Below is an example of a Dimrill Policy.
```Javascript

const Policy = {

  Statement: [
    {
      Effect: "Allow",
      Action: [
        "newOrder:createOrder:distributorPrice",
        "newOrder:editDelivery",
      ],
      Ressource: ["newOrder:"],
    },
    {
      Effect: "Allow",
      Action: [
        "blackeye:displayOrder:draft",
        "blackeye:displayOrder:order",
        "blackeye:displayOrder:proforma",
        "blackeye:displayOrder:invoice",
      ],
      Condition: {
        /*
              Conditions variables:

              Variables are adressed by prefixing them with $ and enclosing in {} like so ${}
              Variables are contained in the following objects:

              req: the request sent to the server
              context: the object targeted by the request, for instance a database document, a database query, etc..
              user: the current user
            
            */
        /* Conditions operators
              - StringStrictlyEquals ===
              - StringEquals ==
              - StringStrictlyNotEquals !==
              - StringNotEquals !=
              - NumericEquals ==
              - NumericNotEquals !=
              - NumericLessThan <
              - NumericLessThanEquals <=
              - NumericGreaterThan <
              - NumericGreaterThanEquals >=
              - DateEquals ==
              - DateNotEquals !=
              - DateLessThan <
              - DateLessThanEquals <=
              - DateGreaterThan >
              - DateGreaterThanEquals >=
              - Bool ==
              - InArray Array.includes(value)
              
           */
        "ToContext:AnyValue:StringStrictlyEquals": {
          "${context.organization.attached}": "${user.id}",
        },
      },
    },
  ],
}
```

## General Guidelines

Each path described in `Action` or `Ressource` must be declared in a `Schema` to be validated, see [Schemas](https://github.com/sosickstudio/dimrill/wiki/Dimrill-Schemas/).

It is recommended to adopt a syntax to maintain consistency while describing paths in a Statement.
Paths should start with `servicename` in lowercase.
The expression must go down the logical path to the targeted function, each step being separated by `:`, considering the following structure:

`service:categoryOne:subCategory:functionTargeted`

Each step must start with a lowercase letter should be written in `camelCase` styled syntax for increased readability, although no style is enforced. There is no limitation on the number of steps.
