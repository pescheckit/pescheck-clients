# Pescheck.Client.Model.V2ProfileDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **Guid** |  | [readonly] 
**Name** | **string** |  | 
**Description** | **string** |  | 
**IsCustom** | **bool** |  | [optional] 
**SubjectType** | **string** | * &#x60;candidate&#x60; - Candidate * &#x60;organisation&#x60; - Organisation  Known values: candidate, organisation. New values may be added; handle unknown values. | [optional] 
**Checks** | [**List&lt;V2ProfileCheckEntry&gt;**](V2ProfileCheckEntry.md) |  | [readonly] 
**TotalPrice** | [**V2Money**](V2Money.md) |  | [readonly] 
**SupportedCountriesOfWork** | **List&lt;string&gt;** |  | [readonly] 
**SupportedCountriesOfResidence** | **List&lt;string&gt;** |  | [readonly] 
**CandidateFields** | **List&lt;Object&gt;** |  | [readonly] 
**CreatesAsDraft** | **bool** |  | [readonly] 
**DraftReasons** | **List&lt;string&gt;** |  | [readonly] 
**CreatedAt** | **DateTime** |  | [readonly] 
**UpdatedAt** | **DateTime** |  | [readonly] 

[[Back to Model list]](../README.md#documentation-for-models) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to README]](../README.md)

