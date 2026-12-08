# Pescheck::V2ScreeningListItem

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  | [readonly] |
| **status** | **String** |  | [optional] |
| **organisation** | [**V2ScreeningDetailOrganisation**](V2ScreeningDetailOrganisation.md) |  |  |
| **profile** | [**V2ScreeningDetailOrganisation**](V2ScreeningDetailOrganisation.md) |  |  |
| **subject_type** | **String** | * &#x60;candidate&#x60; - Candidate * &#x60;organisation&#x60; - Organisation  Known values: candidate, organisation. New values may be added; handle unknown values. | [optional] |
| **candidate** | [**V2Candidate**](V2Candidate.md) |  | [readonly] |
| **screened_organisation** | [**V2ScreeningDetailScreenedOrganisation**](V2ScreeningDetailScreenedOrganisation.md) |  |  |
| **checks** | [**Array&lt;V2ScreeningCheckListItem&gt;**](V2ScreeningCheckListItem.md) |  | [readonly] |
| **candidate_wizard_url** | **String** |  | [readonly] |
| **dashboard_url** | **String** |  | [readonly] |
| **created_at** | **Time** |  | [readonly] |
| **updated_at** | **Time** |  | [readonly] |

## Example

```ruby
require 'pescheck-client'

instance = Pescheck::V2ScreeningListItem.new(
  id: null,
  status: null,
  organisation: null,
  profile: null,
  subject_type: null,
  candidate: null,
  screened_organisation: null,
  checks: null,
  candidate_wizard_url: null,
  dashboard_url: null,
  created_at: null,
  updated_at: null
)
```

