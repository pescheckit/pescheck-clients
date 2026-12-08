
# V2ScreeningDetailScreenedOrganisation

The screened organisation when subject_type is organisation; null for a candidate screening.

## Properties

Name | Type
------------ | -------------
`name` | string
`country` | string
`registrationNumber` | string

## Example

```typescript
import type { V2ScreeningDetailScreenedOrganisation } from '@pescheckit/pescheck-client'

// TODO: Update the object below with actual values
const example = {
  "name": null,
  "country": null,
  "registrationNumber": null,
} satisfies V2ScreeningDetailScreenedOrganisation

console.log(example)

// Convert the instance to a JSON string
const exampleJSON: string = JSON.stringify(example)
console.log(exampleJSON)

// Parse the JSON string back to an object
const exampleParsed = JSON.parse(exampleJSON) as V2ScreeningDetailScreenedOrganisation
console.log(exampleParsed)
```

[[Back to top]](#) [[Back to API list]](../README.md#api-endpoints) [[Back to Model list]](../README.md#models) [[Back to README]](../README.md)


