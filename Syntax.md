# Dimrill.authorize()

`Dimrill.authorize()` is the function you will use to authorise a request.

## Parameters

`drna` - `array` with a `string` with a value of either `Ressource` or `Action` as the first element. And the drna `string` to match as second element

`policies` - `array` containing all the policies passed to authorize the request.

`req` - `object` containing the request made to the server. However it is **Strongly recommended** to extract the properties you might need in your policies. To achieve that pass an `array` containing either a `string` or an `array` with the property/ies you wish to extract as first element, then the req `object` from which said properties must be extracted: `
[["properties","..."] | "property", req, merge]`, more about `req` below.

`user` - `object` containing the user's data necessary for the authorization process.

`context` - `object` additional object containing other data that might be necessary for the authorization process.
 
### req

When passing an array as `req`, properties specified in the first element will be merged to a single object with or without sub-properties depending on whether the value of `merge` is `true` or `false`.

For instance: 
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