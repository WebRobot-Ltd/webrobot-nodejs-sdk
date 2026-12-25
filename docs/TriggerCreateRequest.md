
# TriggerCreateRequest


## Properties

Name | Type
------------ | -------------
`label` | string
`engine` | string
`profileId` | number
`projectId` | string
`jobId` | string
`organizationId` | string

## Example

```typescript
import type { TriggerCreateRequest } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "label": null,
  "engine": null,
  "profileId": null,
  "projectId": null,
  "jobId": null,
  "organizationId": null,
} satisfies TriggerCreateRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as TriggerCreateRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


