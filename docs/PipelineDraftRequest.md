
# PipelineDraftRequest


## Properties

Name | Type
------------ | -------------
`context` | string
`pipelineName` | string
`pipelineYaml` | string
`note` | string

## Example

```typescript
import type { PipelineDraftRequest } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "context": null,
  "pipelineName": null,
  "pipelineYaml": null,
  "note": null,
} satisfies PipelineDraftRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PipelineDraftRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


