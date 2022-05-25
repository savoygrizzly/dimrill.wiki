#Schemas

A Schema is a way to describe the possible paths and parameters for a policy expression.
At the end of each paths the object must contain either a child object with either or both of the keys `Action` or `Ressource` with a Boolean value. If the path takes parameters, the possible parameters must be supplied as an array of object with the key `name`containing the name of the parameter and either or both of the keys `Action` or `Ressource` with a Boolean value.

Schemas have to be generated using the Dimrill.Schema class.

```Javascript
new Dimrill.Schema(
  {
    secretsystem: {
      targets: {
        getTarget: {
          Ressource: true,
        },
        createTarget: [
          {
            name: "targetName",
            Action: true,
          },
          {
            name: "organization",
            Action: true,
          },
          {
            name: "id",
            Ressource: true,
            Action: true,
          },
        ],
      },
      agents: {
        createAgent: {
          Action: true,
        },
        getAgent: {
          Action: true,
          Ressource: true,
        },
        updateAgentInformations: {
          Action: true,
        },
      },
    },
  }
);
```

When using complex authorization structures it is best practice to separate the Schema objects into separate files and to compile them all at the end.