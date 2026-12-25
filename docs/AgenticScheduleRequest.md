
# AgenticScheduleRequest


## Properties

Name | Type
------------ | -------------
`name` | string
`cronExpr` | string
`startRequestJson` | string
`secretName` | string
`secretKey` | string
`enabled` | boolean

## Example

```typescript
import type { AgenticScheduleRequest } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "cronExpr": null,
  "startRequestJson": null,
  "secretName": null,
  "secretKey": null,
  "enabled": null,
} satisfies AgenticScheduleRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AgenticScheduleRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


