
# FetchPayload


## Properties

Name | Type
------------ | -------------
`folder` | string
`limit` | number
`unreadOnly` | boolean
`organizationId` | string

## Example

```typescript
import type { FetchPayload } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "folder": null,
  "limit": null,
  "unreadOnly": null,
  "organizationId": null,
} satisfies FetchPayload

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FetchPayload
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


