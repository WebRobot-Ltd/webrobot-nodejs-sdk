
# JobProjectDto


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`description` | string
`cronSchedule` | string
`enabled` | boolean
`jobIds` | Array&lt;string&gt;
`createdAt` | Date
`updatedAt` | Date

## Example

```typescript
import type { JobProjectDto } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "description": null,
  "cronSchedule": null,
  "enabled": null,
  "jobIds": null,
  "createdAt": null,
  "updatedAt": null,
} satisfies JobProjectDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as JobProjectDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


