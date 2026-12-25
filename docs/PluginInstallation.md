
# PluginInstallation


## Properties

Name | Type
------------ | -------------
`id` | number
`pluginId` | string
`pluginType` | string
`buildType` | string
`buildNumber` | number
`version` | string
`jarPath` | string
`manifestPath` | string
`uiZipPath` | string
`enabled` | boolean
`organizationId` | string
`organizationIdsJson` | string
`mainClass` | string
`description` | string
`installedAt` | Date
`updatedAt` | Date
`enabledAt` | Date
`enabledBy` | string
`installedBy` | string

## Example

```typescript
import type { PluginInstallation } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "pluginId": null,
  "pluginType": null,
  "buildType": null,
  "buildNumber": null,
  "version": null,
  "jarPath": null,
  "manifestPath": null,
  "uiZipPath": null,
  "enabled": null,
  "organizationId": null,
  "organizationIdsJson": null,
  "mainClass": null,
  "description": null,
  "installedAt": null,
  "updatedAt": null,
  "enabledAt": null,
  "enabledBy": null,
  "installedBy": null,
} satisfies PluginInstallation

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PluginInstallation
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


