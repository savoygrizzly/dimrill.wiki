## Declaring a Hook.

Hooks **MUST** be named functions taking a single argument.

Example:
```Javascript
/**
 *
 * @param {array} regexMatch - The result of the regex matching the $ref, contains 3 elements:
 *  - 0 complete str
 *  - 1 Hook Name
 *  - 2 Value of idd (without <>)
 */
const hookFunc = (regexMatch) => {
  return something;
};
```

To add a hook, use the method `Dimrill.addHook(hook: Function, hookContext: Object)`.

Hooks will run using the provided `hookContext`. Therefore every global namespaces, external variables, modules... used inside of the hook must be declared in the context object passed as `hookContext`.

For example:

```Javascript

const PoliciesModel = require("../models/policies.model") //mongoose policies model

const findPolicyById = (regexMatch) => {
  return new Promise(async (resolve) => {
    const policy = await PoliciesModel.findOne({ policy_id: regexMatch[2] });
    resolve(policy ? policy.policy : {});
  });
};

/*
  Now let's add our hook
*/

Dimrill.addHook(findPolicyById, { PoliciesModel: PoliciesModel });
/*
  PoliciesModel will be passed as context, therefore findPolicyById can use it to run.
*/
```

