# V2ProfileCreate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** |  | 
**description** | Option<**String**> |  | [optional][default to ]
**subject_type** | Option<**SubjectType**> | Who the profile screens: candidate (people, the default) or organisation. An organisation profile holds only these checks: watchlist2check.  * `candidate` - Candidate * `organisation` - Organisation (enum: candidate, organisation) | [optional][default to Candidate]
**checks** | [**Vec<models::V2ProfileCheck>**](V2ProfileCheck.md) |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


