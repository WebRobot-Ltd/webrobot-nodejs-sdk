
# TenantInferSegmentRequest


## Properties

Name | Type
------------ | -------------
`url` | string
`segmentationPrompt` | string
`html` | string

## Example

```typescript
import type { TenantInferSegmentRequest } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "url": null,
  "segmentationPrompt": null,
  "html": null,
} satisfies TenantInferSegmentRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as TenantInferSegmentRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


