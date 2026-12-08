

# V2ProfileCreate


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**name** | **String** |  |  |
|**description** | **String** |  |  [optional] |
|**subjectType** | [**SubjectTypeEnum**](#SubjectTypeEnum) | Who the profile screens: candidate (people, the default) or organisation. An organisation profile holds only these checks: watchlist2check.  * &#x60;candidate&#x60; - Candidate * &#x60;organisation&#x60; - Organisation |  [optional] |
|**checks** | [**List&lt;V2ProfileCheck&gt;**](V2ProfileCheck.md) |  |  |



## Enum: SubjectTypeEnum

| Name | Value |
|---- | -----|
| CANDIDATE | &quot;candidate&quot; |
| ORGANISATION | &quot;organisation&quot; |



