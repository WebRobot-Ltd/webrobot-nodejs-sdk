
# ExportOptionsDto


## Properties

Name | Type
------------ | -------------
`includeProjects` | boolean
`includeAgents` | boolean
`includeJobs` | boolean
`includeTasks` | boolean
`includeDatasets` | boolean

## Example

```typescript
import type { ExportOptionsDto } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "includeProjects": null,
  "includeAgents": null,
  "includeJobs": null,
  "includeTasks": null,
  "includeDatasets": null,
} satisfies ExportOptionsDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ExportOptionsDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


