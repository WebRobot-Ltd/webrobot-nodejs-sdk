
# TenantSuggestFieldNamesRequest


## Properties

Name | Type
------------ | -------------
`items` | Array&lt;{ [key: string]: object; }&gt;
`stageName` | string

## Example

```typescript
import type { TenantSuggestFieldNamesRequest } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "items": null,
  "stageName": null,
} satisfies TenantSuggestFieldNamesRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as TenantSuggestFieldNamesRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


