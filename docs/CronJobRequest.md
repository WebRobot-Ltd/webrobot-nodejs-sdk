
# CronJobRequest


## Properties

Name | Type
------------ | -------------
`name` | string
`namespace` | string
`schedule` | string
`webhookUrl` | string
`jobId` | string
`projectId` | string
`clusterProvider` | string
`clusterConfigId` | string
`secretName` | string
`secretKey` | string
`image` | string

## Example

```typescript
import type { CronJobRequest } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "namespace": null,
  "schedule": null,
  "webhookUrl": null,
  "jobId": null,
  "projectId": null,
  "clusterProvider": null,
  "clusterConfigId": null,
  "secretName": null,
  "secretKey": null,
  "image": null,
} satisfies CronJobRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CronJobRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


