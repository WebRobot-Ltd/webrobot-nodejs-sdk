
# TenantCmfStepRequest


## Properties

Name | Type
------------ | -------------
`sessionId` | string
`actions` | Array&lt;{ [key: string]: object; }&gt;
`type` | string
`selector` | string
`text` | string
`ms` | object

## Example

```typescript
import type { TenantCmfStepRequest } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "sessionId": null,
  "actions": null,
  "type": null,
  "selector": null,
  "text": null,
  "ms": null,
} satisfies TenantCmfStepRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as TenantCmfStepRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


