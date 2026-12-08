# PescheckApi.V2ProfileDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **String** |  | [readonly] 
**name** | **String** |  | 
**description** | **String** |  | 
**isCustom** | **Boolean** |  | [optional] 
**subjectType** | **String** | * &#x60;candidate&#x60; - Candidate * &#x60;organisation&#x60; - Organisation  Known values: candidate, organisation. New values may be added; handle unknown values. | [optional] 
**checks** | [**[V2ProfileCheckEntry]**](V2ProfileCheckEntry.md) |  | [readonly] 
**totalPrice** | [**V2Money**](V2Money.md) |  | [readonly] 
**supportedCountriesOfWork** | **[String]** |  | [readonly] 
**supportedCountriesOfResidence** | **[String]** |  | [readonly] 
**candidateFields** | **[Object]** |  | [readonly] 
**createsAsDraft** | **Boolean** |  | [readonly] 
**draftReasons** | **[String]** |  | [readonly] 
**createdAt** | **Date** |  | [readonly] 
**updatedAt** | **Date** |  | [readonly] 


