
# BodyPartMediaType


## Properties

Name | Type
------------ | -------------
`type` | string
`subtype` | string
`parameters` | { [key: string]: string; }
`wildcardType` | boolean
`wildcardSubtype` | boolean

## Example

```typescript
import type { BodyPartMediaType } from ''

// TODO: Update the object below with actual values
const example = {
  "type": null,
  "subtype": null,
  "parameters": null,
  "wildcardType": null,
  "wildcardSubtype": null,
} satisfies BodyPartMediaType

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as BodyPartMediaType
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


