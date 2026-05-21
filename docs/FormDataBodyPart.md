
# FormDataBodyPart


## Properties

Name | Type
------------ | -------------
`contentDisposition` | [ContentDisposition](ContentDisposition.md)
`entity` | object
`headers` | { [key: string]: Array&lt;string&gt;; }
`mediaType` | [BodyPartMediaType](BodyPartMediaType.md)
`messageBodyWorkers` | object
`parent` | [MultiPart](MultiPart.md)
`providers` | object
`name` | string
`value` | string
`formDataContentDisposition` | [FormDataContentDisposition](FormDataContentDisposition.md)
`simple` | boolean
`parameterizedHeaders` | { [key: string]: Array&lt;ParameterizedHeader&gt;; }

## Example

```typescript
import type { FormDataBodyPart } from ''

// TODO: Update the object below with actual values
const example = {
  "contentDisposition": null,
  "entity": null,
  "headers": null,
  "mediaType": null,
  "messageBodyWorkers": null,
  "parent": null,
  "providers": null,
  "name": null,
  "value": null,
  "formDataContentDisposition": null,
  "simple": null,
  "parameterizedHeaders": null,
} satisfies FormDataBodyPart

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as FormDataBodyPart
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


