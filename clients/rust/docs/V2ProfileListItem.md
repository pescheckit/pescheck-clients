# V2ProfileListItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **uuid::Uuid** |  | [readonly]
**name** | **String** |  | 
**description** | Option<**String**> |  | 
**is_custom** | Option<**bool**> |  | [optional]
**subject_type** | Option<**String**> | * `candidate` - Candidate * `organisation` - Organisation  Known values: candidate, organisation. New values may be added; handle unknown values. | [optional]
**check_types** | **Vec<String>** |  | [readonly]
**created_at** | **chrono::DateTime<chrono::FixedOffset>** |  | [readonly]
**updated_at** | **chrono::DateTime<chrono::FixedOffset>** |  | [readonly]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


