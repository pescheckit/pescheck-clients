# V2ScreeningCreate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**profile_id** | **uuid::Uuid** |  | 
**candidate** | Option<[**models::V2Candidate**](V2Candidate.md)> | The candidate, for a candidate profile (every profile unless it says organisation). | [optional]
**screened_organisation** | Option<[**models::V2ScreenedOrganisation**](V2ScreenedOrganisation.md)> | The organisation, for a profile whose subject_type is organisation. Replaces candidate. | [optional]
**checks** | Option<[**Vec<models::V2ScreeningCheck>**](V2ScreeningCheck.md)> |  | [optional]
**screening_notes** | Option<[**Vec<models::V2ScreeningNoteInput>**](V2ScreeningNoteInput.md)> |  | [optional]
**hold_for_screener** | Option<**bool**> | Let a PESCHECK screener complete the VOG. When the only missing input is in the VOG check (no screening profiles chosen, for instance), the screening goes to HOLD, in the screeners' to-do list, instead of DRAFT. Any other missing input still gives DRAFT. | [optional][default to false]
**division_id** | Option<**uuid::Uuid**> | Create the screening for this department instead of the token's own organisation. Omit for the usual case. Same field as on webhook and OAuth application creation. | [optional]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


