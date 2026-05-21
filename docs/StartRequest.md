
# StartRequest


## Properties

Name | Type
------------ | -------------
`profileId` | number
`profileName` | string
`profileUrl` | string
`inputs` | { [key: string]: string; }
`llmProvider` | string
`namespace` | string
`clusterSelector` | string
`image` | string
`workingDir` | string
`entrypoint` | string
`runtimeEnvYaml` | string
`ttlSeconds` | number
`activeDeadlineSeconds` | number
`envPassthrough` | { [key: string]: string; }
`organizationId` | string
`projectId` | string
`userId` | string

## Example

```typescript
import type { StartRequest } from ''

// TODO: Update the object below with actual values
const example = {
  "profileId": null,
  "profileName": null,
  "profileUrl": null,
  "inputs": null,
  "llmProvider": null,
  "namespace": null,
  "clusterSelector": null,
  "image": null,
  "workingDir": null,
  "entrypoint": null,
  "runtimeEnvYaml": null,
  "ttlSeconds": null,
  "activeDeadlineSeconds": null,
  "envPassthrough": null,
  "organizationId": null,
  "projectId": null,
  "userId": null,
} satisfies StartRequest

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as StartRequest
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


