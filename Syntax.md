# Dimrill methods

## Dimrill.authorize(drna: Array,  policies: Array, req: Object, user: Object, context: Object)

`Dimrill.authorize()` is the function you will use to authorise a request.

### Parameters

`drna` Array with a `string` with a value of either `Ressource` or `Action` as the first element. And the drna `string` to match as second element

`policies` Array containing all the policies passed to authorize the request.

`req` Object containing the request made to the server. However it is **Strongly recommended** to extract the properties you might need in your policies. To achieve that, pass an `array` containing either a `string` or an `array` with the property(ies) you wish to extract as first element, then the req `object` from which said properties must be extracted: `
[["properties","..."] | "property", req, keep]`, more about `req` below.

`user` Object containing the user's data necessary for the authorization process.

`context` Additional object containing other data that might be necessary for the authorization process.
 
***

#### req

Can be either a single `object` or an `array` with the following structure:
```
[
  ["properties"]{array} or "property"{string},
  req{object},
  keep{boolean}, (Optional, default is false)
]
```

When passing an array as `req`, properties specified in the first element will be merged to a single object with or without sub-properties depending on whether the value of `keep` is `true` or `false`.

For instance: 

```
[["body","query"], req]
```

With `req` as:

```
{
  body:{
    name:"John Doe"
  },
  query:{
    id:"1234"
  }
}
```

Will become:

```
{
  name:"John Doe",
  id:"1234"
}
```

The properties with same name will however be overwritten. If you wish to prevent this behavior and to keep the structure of the `req` object, add a 3rd argument to the array bearing `true` as a value.

```
[["body","query"], req, true]
```

Will return:
```
{
  body:{
    name:"John Doe"
  },
  query:{
    id:"1234"
  }
}
```

**N.B** when preserving the `req` structure make sure to match the paths in your policies:
```
${req:name} --> ${req:body.name}
```

## Dimrill.createRessourcesMap(pages: Array, policies: Array)

### Parameters

`pages` Array containing drna strings to be matched.

`policies` Array containing the policies to be mapped against.

