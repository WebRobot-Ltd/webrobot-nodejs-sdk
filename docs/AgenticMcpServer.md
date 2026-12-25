
# AgenticMcpServer


## Properties

Name | Type
------------ | -------------
`id` | number
`organizationId` | string
`name` | string
`type` | string
`url` | string
`command` | string
`argsJson` | string
`headersJson` | string
`allow` | string
`enabled` | boolean
`credentialId` | number
`authHeader` | string
`authScheme` | string
`profileIds` | Array&lt;number&gt;
`createdAt` | Date
`updatedAt` | Date
`createdById` | number

## Example

```typescript
import type { AgenticMcpServer } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "organizationId": null,
  "name": null,
  "type": null,
  "url": null,
  "command": null,
  "argsJson": null,
  "headersJson": null,
  "allow": null,
  "enabled": null,
  "credentialId": null,
  "authHeader": null,
  "authScheme": null,
  "profileIds": null,
  "createdAt": null,
  "updatedAt": null,
  "createdById": null,
} satisfies AgenticMcpServer

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AgenticMcpServer
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


