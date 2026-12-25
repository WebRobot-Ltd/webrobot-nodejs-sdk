
# InferPayload


## Properties

Name | Type
------------ | -------------
`prompt` | string
`systemPrompt` | string
`provider` | string
`model` | string
`baseUrl` | string
`appUserEmail` | string

## Example

```typescript
import type { InferPayload } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "prompt": null,
  "systemPrompt": null,
  "provider": null,
  "model": null,
  "baseUrl": null,
  "appUserEmail": null,
} satisfies InferPayload

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as InferPayload
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


