
# EtlLibraryVersionApiDto


## Properties

Name | Type
------------ | -------------
`id` | number
`buildType` | string
`buildNumber` | number
`version` | string
`jarPath` | string
`jarPathObfuscated` | string
`jarSizeBytes` | number
`uploadedAt` | Date
`active` | boolean
`description` | string
`imageTag` | string

## Example

```typescript
import type { EtlLibraryVersionApiDto } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "buildType": null,
  "buildNumber": null,
  "version": null,
  "jarPath": null,
  "jarPathObfuscated": null,
  "jarSizeBytes": null,
  "uploadedAt": null,
  "active": null,
  "description": null,
  "imageTag": null,
} satisfies EtlLibraryVersionApiDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as EtlLibraryVersionApiDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


