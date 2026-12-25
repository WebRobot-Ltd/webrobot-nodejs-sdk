
# JobCompletionWebhookPayload


## Properties

Name | Type
------------ | -------------
`jobId` | string
`executionId` | string
`sparkApplicationName` | string
`status` | string
`outputDatasetPath` | string
`outputDatasetFormat` | string
`outputDatasetSchema` | string
`durationSeconds` | number
`recordsProcessed` | number
`recordsOutput` | number
`outputFileSizeBytes` | number
`partitionsCount` | number
`driverMemoryUsedBytes` | number
`executorMemoryUsedBytes` | number
`executorCount` | number
`totalCpuTimeSeconds` | number
`errorCount` | number
`warningCount` | number
`errorMessage` | string
`additionalMetrics` | { [key: string]: object; }
`startedAt` | string
`completedAt` | string
`sparkUiUrl` | string
`metrics` | { [key: string]: object; }

## Example

```typescript
import type { JobCompletionWebhookPayload } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "jobId": null,
  "executionId": null,
  "sparkApplicationName": null,
  "status": null,
  "outputDatasetPath": null,
  "outputDatasetFormat": null,
  "outputDatasetSchema": null,
  "durationSeconds": null,
  "recordsProcessed": null,
  "recordsOutput": null,
  "outputFileSizeBytes": null,
  "partitionsCount": null,
  "driverMemoryUsedBytes": null,
  "executorMemoryUsedBytes": null,
  "executorCount": null,
  "totalCpuTimeSeconds": null,
  "errorCount": null,
  "warningCount": null,
  "errorMessage": null,
  "additionalMetrics": null,
  "startedAt": null,
  "completedAt": null,
  "sparkUiUrl": null,
  "metrics": null,
} satisfies JobCompletionWebhookPayload

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as JobCompletionWebhookPayload
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


