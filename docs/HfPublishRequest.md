
# HfPublishRequest


## Properties

Name | Type
------------ | -------------
`localPath` | string
`name` | string
`description` | string
`_public` | boolean

## Example

```typescript
import type { HfPublishRequest } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "localPath": null,
  "name": null,
  "description": null,
  "_public": null,
} satisfies HfPublishRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as HfPublishRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


