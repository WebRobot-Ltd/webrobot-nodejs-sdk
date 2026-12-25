
# TenantRagQueryRequest


## Properties

Name | Type
------------ | -------------
`question` | string
`indexName` | string
`retrieverId` | string
`pipelineId` | string
`projectName` | string
`topK` | number
`filters` | { [key: string]: object; }

## Example

```typescript
import type { TenantRagQueryRequest } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "question": null,
  "indexName": null,
  "retrieverId": null,
  "pipelineId": null,
  "projectName": null,
  "topK": null,
  "filters": null,
} satisfies TenantRagQueryRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as TenantRagQueryRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


