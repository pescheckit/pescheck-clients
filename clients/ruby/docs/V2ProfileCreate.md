# Pescheck::V2ProfileCreate

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** |  |  |
| **description** | **String** |  | [optional][default to &#39;&#39;] |
| **subject_type** | **String** | Who the profile screens: candidate (people, the default) or organisation. An organisation profile holds only these checks: watchlist2check.  * &#x60;candidate&#x60; - Candidate * &#x60;organisation&#x60; - Organisation | [optional][default to &#39;candidate&#39;] |
| **checks** | [**Array&lt;V2ProfileCheck&gt;**](V2ProfileCheck.md) |  |  |

## Example

```ruby
require 'pescheck-client'

instance = Pescheck::V2ProfileCreate.new(
  name: null,
  description: null,
  subject_type: null,
  checks: null
)
```

