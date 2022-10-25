# Policies guidelines

Dimrill policies are objects, each policy must contain a `Statement` which is an array of objects.
Each objects in a `Statement` must contain an `Effect` property, for which the value is either `Allow` or `Disallow`, and at least one `Action` or `Ressource` property. Both must bear an Array as value.

A Statement can also have a `Condition` property to describe a certain condition that must be met or a certain query that has to be returned should the Statement be matched, see [Conditions](https://github.com/sosickstudio/dimrill/wiki/Dimrill-Condtions/).

Below is an example of a Dimrill Policy.
```Javascript

const Policy = {
  Version: "2022-05-02",
  id: "a-policy-id",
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

A path such as `service:categoryOne:subCategory:functionTargeted` is called "Dimrill RNA", or DRNA.
It's important to note that DRNA's matchings are case sensitive.

Dimrill also follows a first match rule. It will pick the first matched policy, wether or not a `Condition` is present, and wether or not this `Condition` will be validated.

## Parameters and Wildcards

Parameters are expressed as follow `:parameterName/parameterValue/parameterSubValue`.

Parameters can be written following `camelCase` syntax or not, it is recommended to keep consistency. There is no limitation on the number of expressed parameters.

The use of wildcards `*` is permitted, a wildcard will represent any combination of characters where it is placed.
For example, the wildcard in the following statement: `service:categoryOne:subCategory:*`
Allows access to any of the subsequent steps of `categoryOne:subCategory`

If a wildcard is used as a `parameterValue` or sub-value, it will represent any subsequent value or sub-values for that parameter.
For instance: `:parameterName/*` will include all the following:

```

:parameterName/parameterValue/parameterSubValue
:parameterName/parameterValue/parameterSubValue2/parameterSubSubValue
:parameterName/parameterValue/parameterSubValue2/parameterSubSubValue1
:parameterName/parameterValue/parameterSubValue3/parameterSubSubValue1
:parameterName/parameterValue/parameterSubValue3/parameterSubSubValue2
:parameterName/parameterValue/parameterSubValue3/parameterSubSubValue3
:parameterName/parameterValue/parameterSubValue4/parameterSubSubValue1/somethingElse

```

However `service:categoryOne:subCategory:*parameterName/parameterValue` will include the following
```
service:categoryOne:subCategory:parameterName/parameterValue
service:categoryOne:subCategory:otherParameterName/otherParameterValue:parameterName/parameterValue
```

But not the following
```
service:categoryOne:subCategory:parameterName/parameterValue:otherParameterName/otherParameterValue
service:categoryOne:subCategory:other1ParameterName/other1ParameterValue:parameterName/parameterValue:otherParameterName/otherParameterValue
```

That is because parameters are added to the drna string in the order in which they are declared in the Schema (see [Schemas Parameters](https://github.com/sosickstudio/dimrill/wiki/Dimrill-Schemas#parameters)).

## Using variables in DRNA statement

Variables can be included in DRNA statements, using the `${variable:property}` notation.
Note that **only** the `req` object will be available in a DRNA statement.
Sub-properties can be accesed using the standard dot notation.

**IMPORTANT**
Variables will be extracted from `req.body`, `req.query`, `req.params` directly into the `req` object, possibly overwriting existing properties. 
It is therefore **recommended** to format the `req` passed to Dimrill prior to using it. 

Variables will have all whitespaces replaced by `-`. For example `Wild boar` will be turned into `Wild-boar`. 
This is important as it may cause drna not to be matched and can become a headache. As a general rule it is recommended to format the inputs you would like passed as a drna variable to prevent any mishap.
 

Let's assume we have a request for which the `req` object passed to dimrill looks as follow:
```Javascript
const req = {
    animalName:"Truffier",
    age:2,
    race:"Wild Boar",
    abilities:[
        "fast_running",
        "truffles_finding",
        "giving_cuddles"
    ],
    body:{
        eyes:"blue",
        colors:{
            main:"brown",
            stripes:"black"
        }
    }
};

/*
    With the following context object is passed to Dimrill,

    ${req:animalName} -> Truffier
    ${req:age} -> 2
    ${req:body.eyes} -> blue
    ${req:body.colors.main} -> brown
    ${req:body.colors.stripes} -> black
*/

```

There is no depth limitation on objects. However considering our example and as of **version:1.0.0**, it is currently not possible to access array elements in variables.

```Javascript
/*
    The following will NOT work
    ${req:abilities.0} -> Error
    ${req:abilities[0]} -> Error
*/
```

Using our above example the following statement:

`service:categoryOne:subCategory:functionTargeted:name/${req:animalName}`  
will translate to:

`service:categoryOne:subCategory:functionTargeted:name/Truffier`

It is possible to use multiple variables in the same expression:

`service:categoryOne:subCategory:functionTargeted:nameAndRace/${req:animalName}-${req:race}`

will yield:

`service:categoryOne:subCategory:functionTargeted:name/Truffier-Wild-Boar`

## Including External Policies

Policies can be included as a whole (replacing an entire policy), or as a Statement's segment (inserting a Statement inside the Statement's object or sub-object). 
This feature can be particularly useful to share a single policy across multiple users without having the need to edit every single user's policies.

In order to link an external policy the property `$ref` must be included.
The value of `$ref` should be as follow:

```
#/id:<id_value_here>

OR

#/hookName/id:<id_value_here> //see Hooks

```

```
const Policies = [
  {
    $ref: "#/id:<policyOne>",
  },
  {
    id: "policyOne",
    Version: "2022-05-02",
    Statement: [
      {
        Effect: "Allow",
        Ressource: [
          "files:getSingleFile:fileId/*",
          "files:geFileUpdate",
        ],
        Condition: {
          "ToContext:StringEquals": {
            creator_id: "${user:id}",
          },
        },
      },
    ],
  },
];
```

In the above example the first object in our array of policies will be replaced by the one with the id "policyOne".

If more than one policies shared the same `id`, the first one matching would be returned.

### Policies Hooks

In order to include the `$ref` to external policies, Dimrill will by default look in the `Policies` pass to the `Dimrill.authorize` method. It is possible to specify a "hook"; A function that will be called to fetch the policy specified by `$ref`.

In order to use a hook the name of the hook must be specified in the `$ref`'s value.

```
...

$ref:"#/HookFunc/id:<Value>",

...
```

If a hook with the specified name has been added to Dimrill, it will be called and the results (if any) will be inserted to the Policies being ran by `Dimrill.authorize`.

See Hooks

## Policies ressourcesMap

`Dimrill.createRessourcesMap(pages: Array, policies: Array)`

Matches any partial policy match from Ressource included in the given policies. Useful to create a sitemap that the user has access to.

```Javascript
  const Policies = [
  {
    id: "df4f4",
    Version: "2022-05-02",
    Statement: [
      {
        Effect: "Allow",
        Ressource: [
          "files:getSingleFile:fileId/*",
          "files:geFileUpdate",
          "files:newOrder:pricelist/distributor",
        ],
        Condition: {
          "ToContext:StringEquals": {
            creator_id: "${user:id}",
          },
        },
      },
    ],
  },
];

Dimrill.createRessourcesMap(
    [
      "files:geFileUpdate",
      "files:getSingleFile",
      "files:newOrder:.*",
      "files:newOrder:pricelist/distributor",
    ],
    Policies
  )
);
/*
Returns
  [
    'files:geFileUpdate',
    'files:getSingleFile',
    'files:newOrder:pricelist/distributor'
]
*/
```

## Policies generateCompiledPolicies

`generateCompiledPolicies(policies: Array)`

Will generate the compiled policies when given array of policies. Useful to save ressources as the result can be stored and used in `Dimrill.authorize` instead of having to recompile the policies for a given user every time. 


