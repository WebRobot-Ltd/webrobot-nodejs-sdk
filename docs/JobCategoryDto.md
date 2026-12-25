
# JobCategoryDto


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`description` | string
`icon` | string
`visibility` | string
`enabled` | boolean
`agentIds` | Array&lt;string&gt;
`createdAt` | Date
`updatedAt` | Date
`organizationId` | string

## Example

```typescript
import type { JobCategoryDto } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "description": null,
  "icon": null,
  "visibility": null,
  "enabled": null,
  "agentIds": null,
  "createdAt": null,
  "updatedAt": null,
  "organizationId": null,
} satisfies JobCategoryDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as JobCategoryDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


