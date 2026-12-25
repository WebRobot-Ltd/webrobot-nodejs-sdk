
# TenantGeneratePythonTransformRequest


## Properties

Name | Type
------------ | -------------
`intent` | string
`type` | string
`name` | string
`availableColumns` | Array&lt;string&gt;
`sampleRow` | { [key: string]: object; }

## Example

```typescript
import type { TenantGeneratePythonTransformRequest } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "intent": null,
  "type": null,
  "name": null,
  "availableColumns": null,
  "sampleRow": null,
} satisfies TenantGeneratePythonTransformRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as TenantGeneratePythonTransformRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


