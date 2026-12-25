
# BlogPost


## Properties

Name | Type
------------ | -------------
`id` | number
`site` | string
`slug` | string
`legacyPath` | string
`lang` | string
`title` | string
`excerpt` | string
`contentHtml` | string
`coverImageUrl` | string
`authorName` | string
`categories` | Array&lt;string&gt;
`tags` | Array&lt;string&gt;
`seoTitle` | string
`seoDescription` | string
`canonicalUrl` | string
`status` | string
`publishedAt` | string
`source` | string
`sourceId` | string
`createdBy` | string
`updatedBy` | string
`createdAt` | string
`updatedAt` | string
`path` | string

## Example

```typescript
import type { BlogPost } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "site": null,
  "slug": null,
  "legacyPath": null,
  "lang": null,
  "title": null,
  "excerpt": null,
  "contentHtml": null,
  "coverImageUrl": null,
  "authorName": null,
  "categories": null,
  "tags": null,
  "seoTitle": null,
  "seoDescription": null,
  "canonicalUrl": null,
  "status": null,
  "publishedAt": null,
  "source": null,
  "sourceId": null,
  "createdBy": null,
  "updatedBy": null,
  "createdAt": null,
  "updatedAt": null,
  "path": null,
} satisfies BlogPost

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as BlogPost
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


