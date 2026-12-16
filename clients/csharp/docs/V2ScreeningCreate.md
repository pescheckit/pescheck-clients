# Pescheck.Client.Model.V2ScreeningCreate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ProfileId** | **Guid** |  | 
**Candidate** | [**V2Candidate**](V2Candidate.md) | The candidate, for a candidate profile (every profile unless it says organisation). | [optional] 
**ScreenedOrganisation** | [**V2ScreenedOrganisation**](V2ScreenedOrganisation.md) | The organisation, for a profile whose subject_type is organisation. Replaces candidate. | [optional] 
**Checks** | [**List&lt;V2ScreeningCheck&gt;**](V2ScreeningCheck.md) |  | [optional] 
**ScreeningNotes** | [**List&lt;V2ScreeningNoteInput&gt;**](V2ScreeningNoteInput.md) |  | [optional] 
**HoldForScreener** | **bool** | Let a PESCHECK screener complete the VOG. When the only missing input is in the VOG check (no screening profiles chosen, for instance), the screening goes to HOLD, in the screeners&#39; to-do list, instead of DRAFT. Any other missing input still gives DRAFT. | [optional] [default to false]
**DivisionId** | **Guid** | Create the screening for this department instead of the token&#39;s own organisation. Omit for the usual case. Same field as on webhook and OAuth application creation. | [optional] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

