
# QueryPayload


## Properties

Name | Type
------------ | -------------
`question` | string
`filters` | { [key: string]: string; }
`indexName` | string
`projectName` | string
`topK` | number
`retrieverId` | string
`pipelineId` | string

## Example

```typescript
import type { QueryPayload } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "question": null,
  "filters": null,
  "indexName": null,
  "projectName": null,
  "topK": null,
  "retrieverId": null,
  "pipelineId": null,
} satisfies QueryPayload

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as QueryPayload
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


