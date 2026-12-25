
# ImportOptionsDto


## Properties

Name | Type
------------ | -------------
`targetOrganizationId` | string
`overwriteExisting` | boolean
`importExistingProjects` | boolean
`importExistingAgents` | boolean
`importExistingJobs` | boolean
`importExistingTasks` | boolean
`importExistingDatasets` | boolean

## Example

```typescript
import type { ImportOptionsDto } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "targetOrganizationId": null,
  "overwriteExisting": null,
  "importExistingProjects": null,
  "importExistingAgents": null,
  "importExistingJobs": null,
  "importExistingTasks": null,
  "importExistingDatasets": null,
} satisfies ImportOptionsDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ImportOptionsDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


