# PescheckApi.V2ScreeningDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **String** |  | [readonly] 
**status** | **String** |  | [readonly] 
**organisation** | [**V2ScreeningDetailOrganisation**](V2ScreeningDetailOrganisation.md) |  | 
**profile** | [**V2ScreeningDetailOrganisation**](V2ScreeningDetailOrganisation.md) |  | 
**subjectType** | **String** | * &#x60;candidate&#x60; - Candidate * &#x60;organisation&#x60; - Organisation  Known values: candidate, organisation. New values may be added; handle unknown values. | [readonly] 
**candidate** | [**V2Candidate**](V2Candidate.md) |  | [readonly] 
**screenedOrganisation** | [**V2ScreeningDetailScreenedOrganisation**](V2ScreeningDetailScreenedOrganisation.md) |  | 
**checks** | [**[V2ScreeningCheckEntry]**](V2ScreeningCheckEntry.md) |  | [readonly] 
**screeningNotes** | [**[V2ScreeningNote]**](V2ScreeningNote.md) |  | [readonly] 
**candidateWizardUrl** | **String** | Public wizard URL for the candidate. Null when no check needs candidate input. | [readonly] 
**dashboardUrl** | **String** | Dashboard URL for this screening. | [readonly] 
**createdAt** | **Date** |  | [readonly] 
**updatedAt** | **Date** |  | [readonly] 


