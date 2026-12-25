
# AdminRequest


## Properties

Name | Type
------------ | -------------
`title` | string
`summary` | string
`category` | string
`manifest` | string
`position` | number
`listed` | boolean

## Example

```typescript
import type { AdminRequest } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "title": null,
  "summary": null,
  "category": null,
  "manifest": null,
  "position": null,
  "listed": null,
} satisfies AdminRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AdminRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


