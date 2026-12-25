
# CreatePayload


## Properties

Name | Type
------------ | -------------
`organizationId` | string
`tenantId` | string
`profileId` | number
`vmCount` | number
`namespace` | string
`hetznerToken` | string
`telegramBotToken` | string
`claudeToken` | string

## Example

```typescript
import type { CreatePayload } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "organizationId": null,
  "tenantId": null,
  "profileId": null,
  "vmCount": null,
  "namespace": null,
  "hetznerToken": null,
  "telegramBotToken": null,
  "claudeToken": null,
} satisfies CreatePayload

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CreatePayload
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


