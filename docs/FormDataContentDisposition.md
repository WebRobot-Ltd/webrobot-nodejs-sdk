
# FormDataContentDisposition


## Properties

Name | Type
------------ | -------------
`type` | string
`parameters` | { [key: string]: string; }
`fileName` | string
`creationDate` | Date
`modificationDate` | Date
`readDate` | Date
`size` | number
`name` | string

## Example

```typescript
import type { FormDataContentDisposition } from ''

// TODO: Update the object below with actual values
const example = {
  "type": null,
  "parameters": null,
  "fileName": null,
  "creationDate": null,
  "modificationDate": null,
  "readDate": null,
  "size": null,
  "name": null,
} satisfies FormDataContentDisposition

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FormDataContentDisposition
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


