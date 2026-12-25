
# ProjectScheduleRequest


## Properties

Name | Type
------------ | -------------
`cronSchedule` | string
`enabled` | boolean
`timezone` | string
`jobId` | string
`executionRequestJson` | string

## Example

```typescript
import type { ProjectScheduleRequest } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "cronSchedule": null,
  "enabled": null,
  "timezone": null,
  "jobId": null,
  "executionRequestJson": null,
} satisfies ProjectScheduleRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ProjectScheduleRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


