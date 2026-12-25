
# BugReport


## Properties

Name | Type
------------ | -------------
`id` | number
`organizationId` | string
`reporterUserId` | string
`area` | string
`severity` | string
`title` | string
`description` | string
`stepsToRepro` | string
`expected` | string
`actual` | string
`context` | string
`attachments` | string
`status` | string
`assignee` | string
`resolutionNote` | string
`fixLink` | string
`createdAt` | Date
`updatedAt` | Date

## Example

```typescript
import type { BugReport } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "organizationId": null,
  "reporterUserId": null,
  "area": null,
  "severity": null,
  "title": null,
  "description": null,
  "stepsToRepro": null,
  "expected": null,
  "actual": null,
  "context": null,
  "attachments": null,
  "status": null,
  "assignee": null,
  "resolutionNote": null,
  "fixLink": null,
  "createdAt": null,
  "updatedAt": null,
} satisfies BugReport

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as BugReport
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


