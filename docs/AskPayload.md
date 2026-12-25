
# AskPayload


## Properties

Name | Type
------------ | -------------
`question` | string
`context` | string
`channel` | string
`timeoutSec` | number
`organizationId` | string

## Example

```typescript
import type { AskPayload } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "question": null,
  "context": null,
  "channel": null,
  "timeoutSec": null,
  "organizationId": null,
} satisfies AskPayload

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AskPayload
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


