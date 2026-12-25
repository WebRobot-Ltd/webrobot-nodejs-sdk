
# CompletionPayload


## Properties

Name | Type
------------ | -------------
`status` | string
`errorMessage` | string
`result` | { [key: string]: object; }
`tokens` | { [key: string]: object; }

## Example

```typescript
import type { CompletionPayload } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "status": null,
  "errorMessage": null,
  "result": null,
  "tokens": null,
} satisfies CompletionPayload

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as CompletionPayload
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


