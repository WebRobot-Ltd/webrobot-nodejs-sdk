
# DatasetDto


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`description` | string
`userId` | string
`sourceUrl` | string
`sourceType` | string
`filePath` | string
`fileFormat` | string
`fileSize` | number
`schema` | string
`metadata` | string
`enabled` | boolean
`fieldIds` | Array&lt;string&gt;
`createdAt` | Date
`updatedAt` | Date
`storagePath` | string
`format` | string
`datasetType` | string
`trinoSchema` | string
`storageType` | string
`cloudCredentialId` | number

## Example

```typescript
import type { DatasetDto } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "description": null,
  "userId": null,
  "sourceUrl": null,
  "sourceType": null,
  "filePath": null,
  "fileFormat": null,
  "fileSize": null,
  "schema": null,
  "metadata": null,
  "enabled": null,
  "fieldIds": null,
  "createdAt": null,
  "updatedAt": null,
  "storagePath": null,
  "format": null,
  "datasetType": null,
  "trinoSchema": null,
  "storageType": null,
  "cloudCredentialId": null,
} satisfies DatasetDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as DatasetDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


