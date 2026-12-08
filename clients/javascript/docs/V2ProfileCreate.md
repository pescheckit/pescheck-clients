# PescheckApi.V2ProfileCreate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** |  | 
**description** | **String** |  | [optional] [default to &#39;&#39;]
**subjectType** | **String** | Who the profile screens: candidate (people, the default) or organisation. An organisation profile holds only these checks: watchlist2check.  * &#x60;candidate&#x60; - Candidate * &#x60;organisation&#x60; - Organisation | [optional] [default to &#39;candidate&#39;]
**checks** | [**[V2ProfileCheck]**](V2ProfileCheck.md) |  | 



## Enum: SubjectTypeEnum


* `candidate` (value: `"candidate"`)

* `organisation` (value: `"organisation"`)




