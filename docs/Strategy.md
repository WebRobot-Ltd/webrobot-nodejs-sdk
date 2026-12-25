
# Strategy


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
`format` | string
`spec` | string
`specYaml` | string
`className` | string
`config` | string
`signals` | string
`locked` | boolean
`enc` | boolean
`sourceListingId` | number
`createdAt` | Date
`updatedAt` | Date
`createdById` | number

## Example

```typescript
import type { Strategy } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "version": null,
  "description": null,
  "organizationId": null,
  "endCustomerId": null,
  "enabled": null,
  "format": null,
  "spec": null,
  "specYaml": null,
  "className": null,
  "config": null,
  "signals": null,
  "locked": null,
  "enc": null,
  "sourceListingId": null,
  "createdAt": null,
  "updatedAt": null,
  "createdById": null,
} satisfies Strategy

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as Strategy
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


