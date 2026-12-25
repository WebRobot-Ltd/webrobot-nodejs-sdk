
# PrestoQueryRequest


## Properties

Name | Type
------------ | -------------
`sql` | string
`catalog` | string
`schema` | string
`limit` | number
`offset` | number

## Example

```typescript
import type { PrestoQueryRequest } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "sql": null,
  "catalog": null,
  "schema": null,
  "limit": null,
  "offset": null,
} satisfies PrestoQueryRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as PrestoQueryRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


