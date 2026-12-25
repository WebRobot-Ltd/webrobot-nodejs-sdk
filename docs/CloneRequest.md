
# CloneRequest


## Properties

Name | Type
------------ | -------------
`organizationId` | string
`profileName` | string
`profileDescription` | string
`variableValues` | { [key: string]: object; }

## Example

```typescript
import type { CloneRequest } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "organizationId": null,
  "profileName": null,
  "profileDescription": null,
  "variableValues": null,
} satisfies CloneRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CloneRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


