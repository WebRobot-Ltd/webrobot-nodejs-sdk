
# ByocHardCluster


## Properties

Name | Type
------------ | -------------
`id` | number
`clusterId` | string
`displayName` | string
`organizationId` | string
`orgName` | string
`endpoint` | string
`provider` | string
`region` | string
`channel` | string
`nodeCount` | number
`provisioningStatus` | string
`licenseStatus` | string
`entitlementsJson` | string
`lastSeenAt` | Date
`lastMetricsJson` | string
`setupFeePaid` | boolean
`pricePerNodeEur` | number
`discountPercent` | number
`monthlyPriceEur` | number
`provisionedAt` | Date
`provisionedBy` | string
`heartbeatSecretHash` | string
`accessRequestId` | number
`hetznerCredentialId` | number
`dnsZone` | string
`hcloudSshKeyId` | string
`bastionName` | string
`overlayBackend` | string
`nodeIps` | string
`sshKeySecret` | string
`sshKey` | string
`sshCredentialId` | number
`commitmentMonths` | number
`minBillableNodes` | number
`commitmentUntil` | string
`trialEndsAt` | string
`billingMode` | string
`licensePaidThrough` | Date
`graceDays` | number
`tenancyMode` | string
`notes` | string
`createdAt` | Date
`updatedAt` | Date

## Example

```typescript
import type { ByocHardCluster } from '@webrobot/sdk'

// TODO: Update the object below with actual values
const example = {
  "id": null,
  "clusterId": null,
  "displayName": null,
  "organizationId": null,
  "orgName": null,
  "endpoint": null,
  "provider": null,
  "region": null,
  "channel": null,
  "nodeCount": null,
  "provisioningStatus": null,
  "licenseStatus": null,
  "entitlementsJson": null,
  "lastSeenAt": null,
  "lastMetricsJson": null,
  "setupFeePaid": null,
  "pricePerNodeEur": null,
  "discountPercent": null,
  "monthlyPriceEur": null,
  "provisionedAt": null,
  "provisionedBy": null,
  "heartbeatSecretHash": null,
  "accessRequestId": null,
  "hetznerCredentialId": null,
  "dnsZone": null,
  "hcloudSshKeyId": null,
  "bastionName": null,
  "overlayBackend": null,
  "nodeIps": null,
  "sshKeySecret": null,
  "sshKey": null,
  "sshCredentialId": null,
  "commitmentMonths": null,
  "minBillableNodes": null,
  "commitmentUntil": null,
  "trialEndsAt": null,
  "billingMode": null,
  "licensePaidThrough": null,
  "graceDays": null,
  "tenancyMode": null,
  "notes": null,
  "createdAt": null,
  "updatedAt": null,
} satisfies ByocHardCluster

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as ByocHardCluster
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


