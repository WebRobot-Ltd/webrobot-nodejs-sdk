
# TenantInferFieldsRequest


## Properties

Name | Type
------------ | -------------
`url` | string
`intent` | string
`containerSelector` | string
`stageName` | string
`html` | string

## Example

```typescript
import type { TenantInferFieldsRequest } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "url": null,
  "intent": null,
  "containerSelector": null,
  "stageName": null,
  "html": null,
} satisfies TenantInferFieldsRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as TenantInferFieldsRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


