# PescheckApi.V2ProfileUpdate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **String** |  | 
**description** | **String** |  | [optional] [default to &#39;&#39;]
**subjectType** | **String** | Who the profile screens: candidate (people, the default) or organisation. An organisation profile holds only these checks: watchlist2check. It cannot change: left out or the same, the profile keeps it; another value is rejected.  * &#x60;candidate&#x60; - Candidate * &#x60;organisation&#x60; - Organisation | [optional] 
**checks** | [**[V2ProfileUpdateCheck]**](V2ProfileUpdateCheck.md) |  | 



## Enum: SubjectTypeEnum


* `candidate` (value: `"candidate"`)

* `organisation` (value: `"organisation"`)




