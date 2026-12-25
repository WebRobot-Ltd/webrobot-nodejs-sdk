
# ByocStack


## Properties

Name | Type
------------ | -------------
`id` | number
`name` | string
`description` | string
`icon` | string
`category` | string
`kind` | string
`helmRepo` | string
`helmChart` | string
`helmVersion` | string
`valuesYaml` | string
`manifestYaml` | string
`variablesJson` | string
`organizationId` | string
`enabled` | boolean
`createdAt` | Date
`updatedAt` | Date

## Example

```typescript
import type { ByocStack } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "description": null,
  "icon": null,
  "category": null,
  "kind": null,
  "helmRepo": null,
  "helmChart": null,
  "helmVersion": null,
  "valuesYaml": null,
  "manifestYaml": null,
  "variablesJson": null,
  "organizationId": null,
  "enabled": null,
  "createdAt": null,
  "updatedAt": null,
} satisfies ByocStack

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ByocStack
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


