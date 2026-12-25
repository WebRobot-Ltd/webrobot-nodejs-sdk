
# EsIndexRequest


## Properties

Name | Type
------------ | -------------
`index` | string
`esHost` | string
`esPort` | string
`esScheme` | string
`esUser` | string
`esPassword` | string
`esApiKey` | string
`cloudCredentialId` | string
`idField` | string
`excludeFields` | string
`batchSize` | string
`maxRows` | string
`orgScoped` | string

## Example

```typescript
import type { EsIndexRequest } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "index": null,
  "esHost": null,
  "esPort": null,
  "esScheme": null,
  "esUser": null,
  "esPassword": null,
  "esApiKey": null,
  "cloudCredentialId": null,
  "idField": null,
  "excludeFields": null,
  "batchSize": null,
  "maxRows": null,
  "orgScoped": null,
} satisfies EsIndexRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as EsIndexRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


