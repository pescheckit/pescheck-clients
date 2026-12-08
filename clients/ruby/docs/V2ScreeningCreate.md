# Pescheck::V2ScreeningCreate

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **profile_id** | **String** |  |  |
| **candidate** | [**V2Candidate**](V2Candidate.md) | The candidate, for a candidate profile (every profile unless it says organisation). | [optional] |
| **screened_organisation** | [**V2ScreenedOrganisation**](V2ScreenedOrganisation.md) | The organisation, for a profile whose subject_type is organisation. Replaces candidate. | [optional] |
| **checks** | [**Array&lt;V2ScreeningCheck&gt;**](V2ScreeningCheck.md) |  | [optional] |
| **screening_notes** | [**Array&lt;V2ScreeningNoteInput&gt;**](V2ScreeningNoteInput.md) |  | [optional] |
| **hold_for_screener** | **Boolean** | Let a PESCHECK screener complete the VOG. When the only missing input is in the VOG check (no screening profiles chosen, for instance), the screening goes to HOLD, in the screeners&#39; to-do list, instead of DRAFT. Any other missing input still gives DRAFT. | [optional][default to false] |
| **division_id** | **String** | Create the screening for this department instead of the token&#39;s own organisation. Omit for the usual case. Same field as on webhook and OAuth application creation. | [optional] |

## Example

```ruby
require 'pescheck-client'

instance = Pescheck::V2ScreeningCreate.new(
  profile_id: null,
  candidate: null,
  screened_organisation: null,
  checks: null,
  screening_notes: null,
  hold_for_screener: null,
  division_id: null
)
```

