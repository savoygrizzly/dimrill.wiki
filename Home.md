# Dimrill, a policy based authorisation system

## Getting Started

Dimrill is a policy based authorization module for your NodeJS app's backend, in short it is designed to decide wether or not a certain user has the rights to access ressources or to perfom action in an Authorization flow.
It is meant to be added after the authentification of the request has taken place, (after you checked for a valid JWT for example).

By being policy based rather than role based, Dimrill offers a much finer granular and custom control over authorization, what's more it doesn't enforce a way to apply policies, giving you complete freedom.

## Quickstart

First of all, add Dimrill to your prject using your favorite package manager.

`yarn add dimrill`

or

`npm install dimrill`

From there on you only need to follow 3 more steps to have dimrill implemented:
* Describe your authorization flow in a Schema
* Create a Policy
* Implement the Dimrill method

Let's get it started.

```Javascript
const Dimrill = require("dimrill");

/*
  Let's create a simple Schema to describe our authorization flow.
*/
const Schema = new Dimrill.Schema({
  files: {
    getFile: {
      Ressource: true,
    },
    createFile: [
      {
        name: "fileName",
        Action: true,
      },
    ],
  },
});

/*
  Now let's make a simple Policy for that Schema
*/
const Policies = [
  {
    Version: "2022-05-02",
    Statement: [
      {
        Effect: "Allow",
        Action: ["files:createFile:*fileName/Mission-Report"],
        Ressource: ["files:getFile"],
        Condition: {
          StringEquals: {
            "${user:agentId}": "007",
          },
        },
      },
    ],
  },
];

/*
    For this example and to simplify we'll set Policies, req, user and context manually.
    Keep in mind that:
        - The request (req) will have to be passed to the middleware by express or the framework of your choosing.
        - The user object (user) will have to be extracted from a DB, JWT, or whatever you are implementing to the middleware.
        - The context object (context) will have to be supplied from DB or whatever you want it to be, or be an empty object.
    And finally, the Policies (Altough it is recommended that those are associated in DB to your user), will have to be supplied to Dimrill for every request you wish to authorize
*/
const req = {
    /*
        Note that here, to keep this example basic, req parameters are already extracted from req.body/req.query or whatever the case may be.
    */
    fileName: "Mission Report",
  },
  user = {
    agentId: "007",
    affiliation: "MI6",
    birthdate: "1988-01-05 08:17:51",
    firstName: "James",
    lastName: "Bond",
    rights: ["toKill", "toDrink"],
    weapons: {
      gun: "Beretta",
      watch: "Rolex",
    },
  },
  context = {};

/*
  Finally we'll initialize Dimrill
*/
Dimrill.initialize({
  Schema: Schema
});
/*
  Voilà ! We can now use Dimrill as follow
*/

let authorizer = Dimrill.authorize(
  ["Action", "files:createFile"],
  Policies,
  req,
  user,
  context
);
console.log(authorizer); //{valid:true, query:{}}

``` 

Even though that exemple isn't really how you would implement Dimrill in real case scenario that gives you a rough idea of how quick and simple it would be to setup.

## Real-life example

We will use a simple expressJS + JWT example even though Dimrill isn't specifically as an express middleware, so you can use it with the framework of your choosing.
In the example below we'll setup an authorization flow on a fictional `system` for agent James-Bond - 007.

First of all let's create a new project `mkdir dimrill-express && cd dimrill-express && yarn init`

Then let's install the frameworks we will need `yarn add express jsonwebtoken dimrill dotenv mnogoose bcryptjs`

_N.B You can also download this example by cloning this repository and using the folder in `examples -> express`_

### Project structure

This is what our project structure will look like
```
|-- .env
|-- package.json
|-- app.js
|-- dimrill
   |-- schemas
       |-- agents.dmrl.js
       |-- targets.dmrl.js
   |-- index.js
|-- middlewares
    |-- auth.js
|-- models
    |-- plugins
        |-- index.js
        |-- toJSON.plugin.js
    |-- user-model.js
|-- routes
    |-- agents.js
    |-- targets.js
    |-- auth.js
    |-- index.js
```

### Models
First Let's create the model for our users collection:

```Javascript
//models/users.model.js
const mongoose = require("mongoose");
const bcrypt = require("bcryptjs");
const crypto = require("crypto");

const userSchema = mongoose.Schema(
  {
    agentId: {
      type: String,
      required: true,
      trim: true,
      unique: true,
    },
    affiliation: {
      type: String,
      required: true,
      trim: true,
    },
    birthdate: {
      type: String,
      required: true,
      trim: true,
    },
    firstName: {
      type: String,
      required: true,
      trim: true,
    },
    lastName: {
      type: String,
      required: true,
      trim: true,
    },
    allowed: {
      type: Array,
      required: true,
    },
    weapons: {
      type: Object,
      required: true,
    },
    username: {
      type: String,
      required: true,
      unique: true,
      trim: true,
    },
    password: {
      type: String,
      required: true,
      trim: true,
      minlength: 8,
      validate(value) {
        if (!value.match(/(?=.*\d)(?=.*[a-z])(?=.*[A-Z])(?=.*\W)/)) {
          throw new Error(
            "Password must contain at least one letter, one number and on special character"
          );
        }
      },
      private: true, // used by the toJSON plugin
    },
    salt: {
      type: String,
      default: "salt",
      private: true, // used by the toJSON plugin
    },
    policies: {
      type: Array,
      required: true,
    },
  },
  {
    timestamps: true,
  }
);
// add plugin that converts mongoose to json
userSchema.plugin(toJSON);

userSchema.methods.isPasswordMatch = async function (password) {
  const user = this;
  return bcrypt.compare(user.salt + password, user.password);
};
userSchema.pre("save", async function (next) {
  const user = this;
  if (user.isModified("password")) {
    user.salt = crypto.randomBytes(32).toString("hex");
    user.password = await bcrypt.hash(user.salt + user.password, 8);
  }
  next();
});

/**
 * @typedef User
 */
const User = mongoose.connection.useDb("users").model("User", userSchema);

module.exports = User;

```

The plugins are optional, just make sure to remove `userSchema.plugin(toJSON)` if you don't plan on using it.

### Dimrill Schemas

Now let's write out the Schemas for Dimrill.
We'll use .dmrl in the files that contain a schema to help make them stand out.

```Javascript
//dimrill/schemas/agents.dmrl.js

const agentsSchema = {
  agents: {
    createAgent: {
      Action: true,
    },
    getAgent: {
      Action: true,
      Ressource: true,
    },
    updateAgentInformations: [
      {
        name: "agentId",
        Action: true,
      },
    ],
    getAgentDetails: {
      Ressource: true,
    },
  },
};
module.exports = agentsSchema;

```

```Javascript
//dimrill/schemas/targets.dmrl.js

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
        Ressource: true,
        Action: true,
      },
    ],
  },
};
module.exports = newTargetSchema;

```

Now we'll merge these 2 Schemas into a single one. Doing so allow us to instantiate only a single instance of Dimrill and pass all of our requests through it.

```Javascript
//dimrill/index.js

const Dimrill = require("../../../lib");

/*
  Let's import all our schemas
*/
const agentsSchema = require("./schemas/agents.dmrl.js");
const targetsSchema = require("./schemas/targets.dmrl.js");

/*
  We'll combine all the schemas into a single object so we can pass it to initialze Dimrill
*/
const Schema = new Dimrill.Schema(
  /*
    We are adding them to the "system" property, that will prefix all of our paths with "system".
    However we could use multiple properties to have different prefixes if need be.
    
    Remeber that Schemas are meant to describe the logic of your app's authorization flow.
    It's therefore worth taking a minute to think about the way you want to describe it. Keep it simple and consistent.

  */
  { system: { ...targetsSchema, ...agentsSchema } },
  /*
    Here we will pass the options
  */
  {
    debug: true,
    strict: true,
  }
);
/*
  Now We initialize Dimrill, passing it our Schema as well as choosing mongo for our DB adapter
*/
Dimrill.initialize({
  options: { adapter: "mongo" },
  Schema: Schema,
});
/*
  And finally we export it so we can use it
*/
module.exports = Dimrill;

```

Now that it's done let's setup our app.

### Building the App

```Javascript
//app.js

const express = require("express");
const dotenv = require("dotenv");
const mongoose = require("mongoose");

const app = express();
const port = 3000;

dotenv.config();
/*
  Connect to the DB (that's one way of doing it)
*/
mongoose
  .connect(process.env.URI)
  .then(() => {
    const routes = require("./routes/");
    app.use(express.json());

    app.get("/public", (req, res) => {
      res.send("Hello World!");
    });
    app.use(routes);

    app.listen(port, () => {
      // eslint-disable-next-line no-console
      console.log(`Example app listening on port ${port}`);
    });
  })
  .catch((error) => {
    throw Error(`Connection error ${error}`);
  });

```

Now let's setup our routes.

```Javascript
//routes/agents.js

const express = require("express");
const router = express.Router();
const authorizeToken = require("../middlewares/auth");
router
  .route("/updateAgentInformations")
  .post(
    authorizeToken(["Action", "system:agents:updateAgentInformations"]),
    (req, res) => {
      res.send("Agent updated");
    }
  );

router
  .route("/getAgentDetails")
  .get(
    authorizeToken(["Ressource", "system:agents:getAgentDetails"]),
    (req, res) => {
      console.log(res.locals);
      res.send("Hello Agent!");
    }
  );
module.exports = router;

```

```Javascript
//routes/targets.js

const express = require("express");
const router = express.Router();
const authorizeToken = require("../middlewares/auth");
router
  .route("/createTarget")
  .post(
    authorizeToken(["Action", "system:targets:createTarget"]),
    (req, res) => {
      res.send("Target created");
    }
  );

router
  .route("/getTarget")
  .get(
    authorizeToken(["Ressource", "system:targets:getTarget"]),
    (req, res) => {
      res.send("Hello Target!");
    }
  );
module.exports = router;

```

### Generating the JWT token

In the `routes/auth.js` we'll generate a JWT token when the user sends its credentials.

```Javascript
//routes/auth.js

const express = require("express");
const jwt = require("jsonwebtoken");
const User = require("../models/user.model");

const router = express.Router();
/*
  Route to create a new user
*/
router.route("/createUser").post(async (req, res) => {
  const body = req.body;
  const user = await User.create(body);
  if (user) {
    res.send({ user: user });
  } else {
    res.send({ error: "An error occured" });
  }
});
/*
  Route to create a new JWT token
*/
router.route("/generateToken").post(async (req, res) => {
  const body = req.body;
  if (!body.username || !body.password) {
    return res.send({ error: "Missing username or password" });
  }

  let jwtSecretKey = process.env.JWT_SECRET_KEY;
  const user = await User.findOne({ username: body.username });
  if (!user || !(await user.isPasswordMatch(body.password))) {
    return res.sendStatus(403);
  }
  const userdetails = user;
  delete user.policies;

  let data = {
    sub: user.agentId,
    user: userdetails,
    policies: user.policies,
  };
  const token = jwt.sign(data, jwtSecretKey);
  res.send({ token: token });
});
module.exports = router;

```

### Middlewares

Finally we can add our middleware, it will handle the verification of the JWT token, if that token is valid it will then verify wether or not the user is allowed to access the requested ressource.

```Javascript
//middlewares/auth.js

const jwt = require("jsonwebtoken");

const Dimrill = require("../dimrill");

const authorizeToken = (drna_array) => {
  return (req, res, next) => {
    const authHeader = req.headers["bearer"];
    const token = authHeader || authHeader.split(" ")[1];

    if (token == null) return res.sendStatus(401);
    jwt.verify(token, process.env.JWT_SECRET_KEY, (err, jwt_payload) => {
      if (err) {
        return res.sendStatus(403);
      }
      const policies = jwt_payload.policies,
        user = jwt_payload.user;
      /*
        We might not need to pass the full req object to Dimrill, we will only pass the body if it's a post request,
        otherwise we'll pass the query params.
        */
      const formattedReq = req.method == "POST" ? req.body : req.query;
      const authorizer = Dimrill.authorize(
        drna_array,
        policies,
        formattedReq,
        user,
        {}
      );
      if (authorizer.valid !== true) {
        return res.sendStatus(403);
      }
      /*
        If authorizer returns valid check if it has a query and attach it to res.locals to be used subsequently
      */
      if (
        typeof authorizer.query === "string" ||
        (typeof authorizer.query === "object" &&
          Object.keys(authorizer.query).length >= 1)
      ) {
        /*
          Let's create a property "dimrillQuery" so we can access it later
        */
        res.locals.dimrill_query = authorizer.query;
      }
      next();
    });
  };
};

module.exports = authorizeToken;

``` 

### Testing

Now let's begin testing start the server `node app.js`.
Using Postman or the tool you prefer we will start by creating a new user:
```
POST http://localhost:3000/auth/createUser

With the following json as REQ body:
{
    "username":"jamesbond",
    "password":"Strong/3456Pass_word",
    "agentId":"007",
    "affiliation":"MI6",
    "birthdate":"1970-05-01",
    "firstName":"James",
    "lastName":"Bond",
    "allowed":["toKill"],
    "weapons":{
        "gun":"Berreta"
    },
    "policies":[
      {
        "Version": "2022-05-02",
        "Statement": [
          {
            "Effect": "Allow",
            "Action": ["system:targets:createTarget*:organizationId/09092"],
            "Ressource": ["system:targets:getTarget*"]
          },
          {
            "Effect": "Allow",
            "Action": ["system:agents:updateAgentInformations"],
            "Ressource": ["system:agents:getAgentDetails"],
            "Condition": {
              "StringEquals": {
                "${req:agentId}": "${user:agentId}"
              },
              "ToContext:StringEquals": {
                "agentId": "${user:agentId}"
              }
            }
          }
        ]
      }
    ]
}

```

Once the user has been created let's grab ourselves a token using the user we just created

```
POST http://localhost:3000/auth/generateToken

{
  "username":"jamesbond",
  "password":"Strong/3456Pass_word",
}

```

Copy the returned token to include it in the Headers.

Let's test if it worked:
```
GET http://localhost:3000/agents/getAgentDetails?agentId=007
HEADERS [
  "bearer":<jwt_token
]
```

will return `200 - Hello Agent!`.

```
GET http://localhost:3000/agents/getAgentDetails?agentId=009
HEADERS [
  "bearer":<jwt_token
]
```

will return `403 - Forbidden`.

Feel free to play around, you're done setting up a basic Dimrill authorization flow.