
# StartPayload


## Properties

Name | Type
------------ | -------------
`profileId` | number
`profileName` | string
`appUserEmail` | string
`profileUrl` | string
`inputs` | { [key: string]: string; }
`forceReauthor` | boolean
`maxBudgetUsd` | number
`budgetCeiling` | boolean
`maxTurns` | number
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
`hpcCredentialId` | number
`hpcTime` | string
`hpcPartition` | string
`hpcAccount` | string
`hpcWorkers` | number
`hpcWorkerCpus` | number
`hpcNodes` | number
`hpcLlmModel` | string
`hpcLlmGpus` | number
`hpcLlmMaxModelLen` | number
`hpcLlmToolParser` | string
`runpodCredentialId` | number
`runpodGpuType` | string
`runpodGpuCount` | number
`runpodCpuFlavor` | string
`runpodVcpu` | number
`runpodHours` | number
`runpodDataCenter` | string
`runpodCloud` | string
`runpodDiskGb` | number
`runpodLlmModel` | string
`runpodLlmModelId` | string
`runpodLlmMaxModelLen` | number
`runpodLlmToolParser` | string
`runpodLlmApi` | string
`runpodLlmReasoningParser` | string
`runpodVllmVersion` | string
`partitioning` | { [key: string]: object; }
`useEphemeralVms` | boolean
`vmCount` | number
`vmSize` | string
`vmRoles` | Array&lt;string&gt;
`cloudCredentials` | { [key: string]: string; }
`hetznerCredentialId` | number
`engine` | string
`useEphemeralElasticBrowserVms` | boolean
`elasticBrowserVmCount` | number
`camoufoxMode` | string
`elasticBrowserCloudCredentialId` | number
`elasticBrowserVmLifecycle` | string

## Example

```typescript
import type { StartPayload } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "profileId": null,
  "profileName": null,
  "appUserEmail": null,
  "profileUrl": null,
  "inputs": null,
  "forceReauthor": null,
  "maxBudgetUsd": null,
  "budgetCeiling": null,
  "maxTurns": null,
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
  "hpcCredentialId": null,
  "hpcTime": null,
  "hpcPartition": null,
  "hpcAccount": null,
  "hpcWorkers": null,
  "hpcWorkerCpus": null,
  "hpcNodes": null,
  "hpcLlmModel": null,
  "hpcLlmGpus": null,
  "hpcLlmMaxModelLen": null,
  "hpcLlmToolParser": null,
  "runpodCredentialId": null,
  "runpodGpuType": null,
  "runpodGpuCount": null,
  "runpodCpuFlavor": null,
  "runpodVcpu": null,
  "runpodHours": null,
  "runpodDataCenter": null,
  "runpodCloud": null,
  "runpodDiskGb": null,
  "runpodLlmModel": null,
  "runpodLlmModelId": null,
  "runpodLlmMaxModelLen": null,
  "runpodLlmToolParser": null,
  "runpodLlmApi": null,
  "runpodLlmReasoningParser": null,
  "runpodVllmVersion": null,
  "partitioning": null,
  "useEphemeralVms": null,
  "vmCount": null,
  "vmSize": null,
  "vmRoles": null,
  "cloudCredentials": null,
  "hetznerCredentialId": null,
  "engine": null,
  "useEphemeralElasticBrowserVms": null,
  "elasticBrowserVmCount": null,
  "camoufoxMode": null,
  "elasticBrowserCloudCredentialId": null,
  "elasticBrowserVmLifecycle": null,
} satisfies StartPayload

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as StartPayload
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


