# PescheckApi.V2ScreeningListItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **String** |  | [readonly] 
**status** | **String** |  | [optional] 
**organisation** | [**V2ScreeningDetailOrganisation**](V2ScreeningDetailOrganisation.md) |  | 
**profile** | [**V2ScreeningDetailOrganisation**](V2ScreeningDetailOrganisation.md) |  | 
**subjectType** | **String** | * &#x60;candidate&#x60; - Candidate * &#x60;organisation&#x60; - Organisation  Known values: candidate, organisation. New values may be added; handle unknown values. | [optional] 
**candidate** | [**V2Candidate**](V2Candidate.md) |  | [readonly] 
**screenedOrganisation** | [**V2ScreeningDetailScreenedOrganisation**](V2ScreeningDetailScreenedOrganisation.md) |  | 
**checks** | [**[V2ScreeningCheckListItem]**](V2ScreeningCheckListItem.md) |  | [readonly] 
**candidateWizardUrl** | **String** |  | [readonly] 
**dashboardUrl** | **String** |  | [readonly] 
**createdAt** | **Date** |  | [readonly] 
**updatedAt** | **Date** |  | [readonly] 


