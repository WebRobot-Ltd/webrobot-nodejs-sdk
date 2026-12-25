
# RichiestaRuntime


## Properties

Name | Type
------------ | -------------
`engine` | string
`version` | string
`email` | string
`notes` | string

## Example

```typescript
import type { RichiestaRuntime } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "engine": null,
  "version": null,
  "email": null,
  "notes": null,
} satisfies RichiestaRuntime

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as RichiestaRuntime
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


