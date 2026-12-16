# V2ProfileDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **uuid::Uuid** |  | [readonly]
**name** | **String** |  | 
**description** | Option<**String**> |  | 
**is_custom** | Option<**bool**> |  | [optional]
**subject_type** | Option<**String**> | * `candidate` - Candidate * `organisation` - Organisation  Known values: candidate, organisation. New values may be added; handle unknown values. | [optional]
**checks** | [**Vec<models::V2ProfileCheckEntry>**](V2ProfileCheckEntry.md) |  | [readonly]
**total_price** | [**models::V2Money**](V2Money.md) |  | [readonly]
**supported_countries_of_work** | **Vec<String>** |  | [readonly]
**supported_countries_of_residence** | **Vec<String>** |  | [readonly]
**candidate_fields** | **Vec<serde_json::Value>** |  | [readonly]
**creates_as_draft** | **bool** |  | [readonly]
**draft_reasons** | **Vec<String>** |  | [readonly]
**created_at** | **chrono::DateTime<chrono::FixedOffset>** |  | [readonly]
**updated_at** | **chrono::DateTime<chrono::FixedOffset>** |  | [readonly]

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


