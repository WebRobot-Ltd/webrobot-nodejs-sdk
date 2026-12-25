
# JobDto


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`description` | string
`projectId` | string
`agentId` | string
`inputDatasetId` | string
`cloudCredentialId` | string
`cloudCredentialIds` | Array&lt;string&gt;
`executionStatus` | string
`scheduledTime` | Date
`enabled` | boolean
`taskIds` | Array&lt;string&gt;
`createdAt` | Date
`updatedAt` | Date
`jobType` | string

## Example

```typescript
import type { JobDto } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "description": null,
  "projectId": null,
  "agentId": null,
  "inputDatasetId": null,
  "cloudCredentialId": null,
  "cloudCredentialIds": null,
  "executionStatus": null,
  "scheduledTime": null,
  "enabled": null,
  "taskIds": null,
  "createdAt": null,
  "updatedAt": null,
  "jobType": null,
} satisfies JobDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as JobDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


