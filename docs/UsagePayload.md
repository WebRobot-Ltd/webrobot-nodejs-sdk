
# UsagePayload


## Properties

Name | Type
------------ | -------------
`organizationId` | string
`ref` | string
`slug` | string
`model` | string
`tokensIn` | number
`tokensOut` | number
`cacheRead` | number
`cacheWrite` | number

## Example

```typescript
import type { UsagePayload } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "organizationId": null,
  "ref": null,
  "slug": null,
  "model": null,
  "tokensIn": null,
  "tokensOut": null,
  "cacheRead": null,
  "cacheWrite": null,
} satisfies UsagePayload

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as UsagePayload
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


