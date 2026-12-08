# Pescheck::V2ScreeningDetail

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **id** | **String** |  | [readonly] |
| **status** | **String** |  | [readonly] |
| **organisation** | [**V2ScreeningDetailOrganisation**](V2ScreeningDetailOrganisation.md) |  |  |
| **profile** | [**V2ScreeningDetailOrganisation**](V2ScreeningDetailOrganisation.md) |  |  |
| **subject_type** | **String** | * &#x60;candidate&#x60; - Candidate * &#x60;organisation&#x60; - Organisation  Known values: candidate, organisation. New values may be added; handle unknown values. | [readonly] |
| **candidate** | [**V2Candidate**](V2Candidate.md) |  | [readonly] |
| **screened_organisation** | [**V2ScreeningDetailScreenedOrganisation**](V2ScreeningDetailScreenedOrganisation.md) |  |  |
| **checks** | [**Array&lt;V2ScreeningCheckEntry&gt;**](V2ScreeningCheckEntry.md) |  | [readonly] |
| **screening_notes** | [**Array&lt;V2ScreeningNote&gt;**](V2ScreeningNote.md) |  | [readonly] |
| **candidate_wizard_url** | **String** | Public wizard URL for the candidate. Null when no check needs candidate input. | [readonly] |
| **dashboard_url** | **String** | Dashboard URL for this screening. | [readonly] |
| **created_at** | **Time** |  | [readonly] |
| **updated_at** | **Time** |  | [readonly] |

## Example

```ruby
require 'pescheck-client'

instance = Pescheck::V2ScreeningDetail.new(
  id: null,
  status: null,
  organisation: null,
  profile: null,
  subject_type: null,
  candidate: null,
  screened_organisation: null,
  checks: null,
  screening_notes: null,
  candidate_wizard_url: null,
  dashboard_url: null,
  created_at: null,
  updated_at: null
)
```

