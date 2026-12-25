
# AgenticProfile


## Properties

Name | Type
------------ | -------------
`id` | number
`name` | string
`version` | string
`description` | string
`organizationId` | string
`endCustomerId` | string
`enabled` | boolean
`spec` | string
`specYaml` | string
`createdAt` | Date
`updatedAt` | Date
`createdById` | number
`ownerUserId` | string
`locked` | boolean
`sourceListingId` | number
`surface` | string

## Example

```typescript
import type { AgenticProfile } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "version": null,
  "description": null,
  "organizationId": null,
  "endCustomerId": null,
  "enabled": null,
  "spec": null,
  "specYaml": null,
  "createdAt": null,
  "updatedAt": null,
  "createdById": null,
  "ownerUserId": null,
  "locked": null,
  "sourceListingId": null,
  "surface": null,
} satisfies AgenticProfile

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AgenticProfile
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


