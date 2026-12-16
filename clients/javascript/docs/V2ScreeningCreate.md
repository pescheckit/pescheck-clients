# PescheckApi.V2ScreeningCreate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**profileId** | **String** |  | 
**candidate** | [**V2Candidate**](V2Candidate.md) | The candidate, for a candidate profile (every profile unless it says organisation). | [optional] 
**screenedOrganisation** | [**V2ScreenedOrganisation**](V2ScreenedOrganisation.md) | The organisation, for a profile whose subject_type is organisation. Replaces candidate. | [optional] 
**checks** | [**[V2ScreeningCheck]**](V2ScreeningCheck.md) |  | [optional] 
**screeningNotes** | [**[V2ScreeningNoteInput]**](V2ScreeningNoteInput.md) |  | [optional] 
**holdForScreener** | **Boolean** | Let a PESCHECK screener complete the VOG. When the only missing input is in the VOG check (no screening profiles chosen, for instance), the screening goes to HOLD, in the screeners&#39; to-do list, instead of DRAFT. Any other missing input still gives DRAFT. | [optional] [default to false]
**divisionId** | **String** | Create the screening for this department instead of the token&#39;s own organisation. Omit for the usual case. Same field as on webhook and OAuth application creation. | [optional] 


