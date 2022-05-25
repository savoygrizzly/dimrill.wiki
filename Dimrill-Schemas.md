# Schemas

## General guidelines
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

## Parameters

**When declaring parameters in a Schema it's important to remember that the drna string that will be used to authorise the request will have its parameters (if it has any); Added in the order in which parameters are declared in the Schema.**

For instance this Schema:
```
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
```

Will return `createTarget:targetName/<targetName_value>:organization/<organization_value>:id/<id_value>`.
Therefore a drna path like this `createTarget:*organization/<some_value>*`, would be a match.

However `createTarget:*organization/<some_value>` would not necessarily match, since the parameter organization is not necessarily the last one supplied.
 
## Example

When using complex authorization structures it is best practice to separate the Schema objects into separate files and to compile them all at the end.

```Javascript
//schemas/new-target.dmrl.js
const newTargetSchema = {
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
        name: "organizationId",
        Action: true,
        Ressource: true,
      },
    ],
  },
};
module.exports = newTargetSchema;
```

```Javascript
//schemas/agents.dmrl.js
const agentsSchema = {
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
};
module.exports = agentsSchema;
```

```Javascript
//schemas/schema.js
const agentsSchema = require("./agents.dmrl.js");
const targetsSchema = require("./targets.dmrl.js");
module.exports = { ...targetsSchema, ...agentsSchema };
```

You can then use the object from `schemas/schema.js` where you choose to implement Dimrill:

```Javascript
//middleware/some-middleware.js
const Dimrill = require("../index"); //need to replace by "dimrill" when package is published

const Schema = require("./schemas/schema");

const compiledSchema = new Dimrill.Schema(
  {
    secretsystem: Schema,
  }
);
```

Let's see this schema implemented with the following example.

To keep this example simple we'll set Policies, req, user and context manually inside the middleware. In practice this will never be the case.
Keep in mind that:

- The request (req) will have to be passed to the middleware by express or the framework of your choosing.
- The user object (user) will have to be extracted from a DB, JWT, or whatever you are implementing to the middleware.
- The context object (context) will have to be supplied from DB or whatever you want it to be.

```Javascript
//some-middleware.js

const Dimrill = require("../index");

const Schema = require("./schemas/schema");

const extendedSchema = new Dimrill.Schema({
  secretsystem: Schema,
});
/*
    Let's set them.
*/
const req = {
    /*
        Note that here, to keep this example reaaaally basic, req parameters are already extracted from req.body/req.query or whatever the case may be.
    */
    agentId: "007",
    targetName: "Renard",
    organizationId: "09092",
  },
  user = {
    agentId: "007",
    affiliation: "MI6",
    birthdate: "1988-01-05 08:17:51",
    name: "James John Bond",
    rights: ["toKill", "toDrink"],
    weapons: {
      gun: "Beretta",
      watch: "Rolex",
    },
  },
  context = {
    target: {
      name: "Renard",
      nationality: {
        name: "Russian",
        country_code: "RU",
      },
    },
  };
```

And then let's set the policies. Usually you would fetch those from a user profile in a DB, or from a file depending on your use case. Altough you could fetch those from a JWT it is **NOT** recommended due to the size multiple policies might add up to.

Policies will have to be supplied to Dimrill for every request you wish to authorize.

```Javascript
//some-middleware.js
//...
const Policies = [
  {
    Version: "2022-05-02",
    Statement: [
      {
        Effect: "Allow",
        /*
            We'll allow Bond to create any new target as long as the organization parameter is the one from Renard's (09092)
            We'll also allow him to see any targets in the system
        */
        Action: ["secretsystem:targets:createTarget:*:organizationId/09092"],
        Ressource: ["secretsystem:targets:getTarget*"],
      },
      {
        Effect: "Allow",
        /*
            Here we'll allow Bond to update the agent informations in the system.
            We only allow it if the agentId passed to the request is his
        */
        Action: [
          "secretsystem:agents:updateAgentInformations:agentId/${user:agentId}",
        ],
        /*
            To make sure he doesnt cheat we will add some conditions to that policy's statement.
        */
        Condition: {
          /*
            First let's check that the agentId specified in the request matches the ones in bond's user object.
          */
          StringEquals: {
            "${req:agentId}": "${user:agentId}",
          },
          /*
            We could also add this line to the returned query.
            That way we could add the returned context to the DB call that will update the informations
          */
          "ToContext:StringEquals": {
            "agentId": "${user:agentId}", //will return {user.id:"bond"}
          },
          /*
            In mongoose we could implement that by doing:

            agents.updateOne(authorizer.query,{newInfos}) which would read -> agents.updateOne({user.id:"bond"},{newInfos})

          */
        },
      },
    ],
  },
];
```

Then we can perform the initialization of Dimrill's module.

```Javascript
//some-middleware.js
//...

Dimrill.initialize({ options: { adapter: "mongo" }, Schema: extendedSchema });

```

Finally let's authorize some requests !

```Javascript
//some-middleware.js
//...
let authorizer = Dimrill.authorize(
  ["Action", "secretsystem:targets:createTarget"],
  Policies,
  req,
  user,
  context
);
console.log(authorizer); // { valid: true, query: {} }

authorizer = Dimrill.authorize(
  ["Action", "secretsystem:agents:updateAgentInformations"],
  Policies,
  req,
  user,
  context
);
console.log(authorizer); //{ valid: true, query: { 'agentId': '007' } }

```