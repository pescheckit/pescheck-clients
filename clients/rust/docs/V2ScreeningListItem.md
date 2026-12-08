# V2ScreeningListItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **uuid::Uuid** |  | [readonly]
**status** | Option<**String**> |  | [optional]
**organisation** | Option<[**models::V2ScreeningDetailOrganisation**](V2ScreeningDetailOrganisation.md)> |  | 
**profile** | Option<[**models::V2ScreeningDetailOrganisation**](V2ScreeningDetailOrganisation.md)> |  | 
**subject_type** | Option<**String**> | * `candidate` - Candidate * `organisation` - Organisation  Known values: candidate, organisation. New values may be added; handle unknown values. | [optional]
**candidate** | [**models::V2Candidate**](V2Candidate.md) |  | [readonly]
**screened_organisation** | Option<[**models::V2ScreeningDetailScreenedOrganisation**](V2ScreeningDetailScreenedOrganisation.md)> |  | 
**checks** | [**Vec<models::V2ScreeningCheckListItem>**](V2ScreeningCheckListItem.md) |  | [readonly]
**candidate_wizard_url** | Option<**String**> |  | [readonly]
**dashboard_url** | **String** |  | [readonly]
**created_at** | **chrono::DateTime<chrono::FixedOffset>** |  | [readonly]
**updated_at** | **chrono::DateTime<chrono::FixedOffset>** |  | [readonly]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


