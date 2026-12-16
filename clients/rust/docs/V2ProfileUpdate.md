# V2ProfileUpdate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** |  | 
**description** | Option<**String**> |  | [optional][default to ]
**subject_type** | Option<**SubjectType**> | Who the profile screens: candidate (people, the default) or organisation. An organisation profile holds only these checks: watchlist2check. It cannot change: left out or the same, the profile keeps it; another value is rejected.  * `candidate` - Candidate * `organisation` - Organisation (enum: candidate, organisation) | [optional]
**checks** | [**Vec<models::V2ProfileUpdateCheck>**](V2ProfileUpdateCheck.md) |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)


