# Pescheck.Client.Model.V2ProfileCreate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** |  | 
**Description** | **string** |  | [optional] [default to ""]
**SubjectType** | **string** | Who the profile screens: candidate (people, the default) or organisation. An organisation profile holds only these checks: watchlist2check.  * &#x60;candidate&#x60; - Candidate * &#x60;organisation&#x60; - Organisation | [optional] [default to SubjectTypeEnum.Candidate]
**Checks** | [**List&lt;V2ProfileCheck&gt;**](V2ProfileCheck.md) |  | 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

