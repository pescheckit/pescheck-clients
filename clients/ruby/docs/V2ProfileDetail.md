# Pescheck::V2ProfileDetail

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  | [readonly] |
| **name** | **String** |  |  |
| **description** | **String** |  |  |
| **is_custom** | **Boolean** |  | [optional] |
| **subject_type** | **String** | * &#x60;candidate&#x60; - Candidate * &#x60;organisation&#x60; - Organisation  Known values: candidate, organisation. New values may be added; handle unknown values. | [optional] |
| **checks** | [**Array&lt;V2ProfileCheckEntry&gt;**](V2ProfileCheckEntry.md) |  | [readonly] |
| **total_price** | [**V2Money**](V2Money.md) |  | [readonly] |
| **supported_countries_of_work** | **Array&lt;String&gt;** |  | [readonly] |
| **supported_countries_of_residence** | **Array&lt;String&gt;** |  | [readonly] |
| **candidate_fields** | **Array&lt;Object&gt;** |  | [readonly] |
| **creates_as_draft** | **Boolean** |  | [readonly] |
| **draft_reasons** | **Array&lt;String&gt;** |  | [readonly] |
| **created_at** | **Time** |  | [readonly] |
| **updated_at** | **Time** |  | [readonly] |

## Example

```ruby
require 'pescheck-client'

instance = Pescheck::V2ProfileDetail.new(
  id: null,
  name: null,
  description: null,
  is_custom: null,
  subject_type: null,
  checks: null,
  total_price: null,
  supported_countries_of_work: null,
  supported_countries_of_residence: null,
  candidate_fields: null,
  creates_as_draft: null,
  draft_reasons: null,
  created_at: null,
  updated_at: null
)
```

