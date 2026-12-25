
# TrainingRequestBean


## Properties

Name | Type
------------ | -------------
`name` | string
`model` | string
`trainingFile` | string
`validationFile` | string
`datasetId` | string
`hyperparameters` | { [key: string]: object; }

## Example

```typescript
import type { TrainingRequestBean } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "model": null,
  "trainingFile": null,
  "validationFile": null,
  "datasetId": null,
  "hyperparameters": null,
} satisfies TrainingRequestBean

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as TrainingRequestBean
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


