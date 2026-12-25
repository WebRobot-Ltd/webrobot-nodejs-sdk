
# TaskDto


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`description` | string
`jobId` | string
`botId` | string
`outputDatasetId` | string
`taskType` | string
`executionReferenceId` | string
`executionStatus` | string
`executionLog` | string
`scheduledTime` | Date
`executionMode` | string
`enabled` | boolean
`apiKey` | string
`createdAt` | Date
`updatedAt` | Date

## Example

```typescript
import type { TaskDto } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "description": null,
  "jobId": null,
  "botId": null,
  "outputDatasetId": null,
  "taskType": null,
  "executionReferenceId": null,
  "executionStatus": null,
  "executionLog": null,
  "scheduledTime": null,
  "executionMode": null,
  "enabled": null,
  "apiKey": null,
  "createdAt": null,
  "updatedAt": null,
} satisfies TaskDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as TaskDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


