# Pescheck::V2ProfileUpdate

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **name** | **String** |  |  |
| **description** | **String** |  | [optional][default to &#39;&#39;] |
| **subject_type** | **String** | Who the profile screens: candidate (people, the default) or organisation. An organisation profile holds only these checks: watchlist2check. It cannot change: left out or the same, the profile keeps it; another value is rejected.  * &#x60;candidate&#x60; - Candidate * &#x60;organisation&#x60; - Organisation | [optional] |
| **checks** | [**Array&lt;V2ProfileUpdateCheck&gt;**](V2ProfileUpdateCheck.md) |  |  |

## Example

```ruby
require 'pescheck-client'

instance = Pescheck::V2ProfileUpdate.new(
  name: null,
  description: null,
  subject_type: null,
  checks: null
)
```

