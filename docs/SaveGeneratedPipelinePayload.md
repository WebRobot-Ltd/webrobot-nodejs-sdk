
# SaveGeneratedPipelinePayload


## Properties

Name | Type
------------ | -------------
`pipelineName` | string
`pipelineYaml` | string
`execute` | boolean
`datasetId` | number
`engine` | string
`organizationId` | string
`agentId` | number

## Example

```typescript
import type { SaveGeneratedPipelinePayload } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "pipelineName": null,
  "pipelineYaml": null,
  "execute": null,
  "datasetId": null,
  "engine": null,
  "organizationId": null,
  "agentId": null,
} satisfies SaveGeneratedPipelinePayload

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as SaveGeneratedPipelinePayload
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


