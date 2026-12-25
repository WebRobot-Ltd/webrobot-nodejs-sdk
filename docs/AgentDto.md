
# AgentDto


## Properties

Name | Type
------------ | -------------
`id` | string
`name` | string
`description` | string
`enabled` | boolean
`apiEndpoint` | string
`executionMode` | string
`categoryId` | string
`type` | string
`role` | string
`backstory` | string
`defaultPrompt` | string
`prompts` | string
`config` | string
`code` | string
`codeTypeId` | string
`pysparkCode` | string
`pythonExtensions` | string
`stackType` | string
`organizationId` | string
`generatedAt` | Date
`toolIds` | Array&lt;string&gt;
`createdAt` | Date
`updatedAt` | Date
`pipelineYaml` | string

## Example

```typescript
import type { AgentDto } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "name": null,
  "description": null,
  "enabled": null,
  "apiEndpoint": null,
  "executionMode": null,
  "categoryId": null,
  "type": null,
  "role": null,
  "backstory": null,
  "defaultPrompt": null,
  "prompts": null,
  "config": null,
  "code": null,
  "codeTypeId": null,
  "pysparkCode": null,
  "pythonExtensions": null,
  "stackType": null,
  "organizationId": null,
  "generatedAt": null,
  "toolIds": null,
  "createdAt": null,
  "updatedAt": null,
  "pipelineYaml": null,
} satisfies AgentDto

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as AgentDto
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


