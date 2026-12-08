# Pescheck::V2ProfileListItem

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  | [readonly] |
| **name** | **String** |  |  |
| **description** | **String** |  |  |
| **is_custom** | **Boolean** |  | [optional] |
| **subject_type** | **String** | * &#x60;candidate&#x60; - Candidate * &#x60;organisation&#x60; - Organisation  Known values: candidate, organisation. New values may be added; handle unknown values. | [optional] |
| **check_types** | **Array&lt;String&gt;** |  | [readonly] |
| **created_at** | **Time** |  | [readonly] |
| **updated_at** | **Time** |  | [readonly] |

## Example

```ruby
require 'pescheck-client'

instance = Pescheck::V2ProfileListItem.new(
  id: null,
  name: null,
  description: null,
  is_custom: null,
  subject_type: null,
  check_types: null,
  created_at: null,
  updated_at: null
)
```

