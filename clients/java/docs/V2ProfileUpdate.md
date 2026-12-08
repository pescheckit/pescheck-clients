

# V2ProfileUpdate

Replaces the profile - name, description and full checks list. Entries matched by profile_check_id are updated in place; entries without one are added; existing checks not referenced in the request are removed.

## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**name** | **String** |  |  |
|**description** | **String** |  |  [optional] |
|**subjectType** | [**SubjectTypeEnum**](#SubjectTypeEnum) | Who the profile screens: candidate (people, the default) or organisation. An organisation profile holds only these checks: watchlist2check. It cannot change: left out or the same, the profile keeps it; another value is rejected.  * &#x60;candidate&#x60; - Candidate * &#x60;organisation&#x60; - Organisation |  [optional] |
|**checks** | [**List&lt;V2ProfileUpdateCheck&gt;**](V2ProfileUpdateCheck.md) |  |  |



## Enum: SubjectTypeEnum

| Name | Value |
|---- | -----|
| CANDIDATE | &quot;candidate&quot; |
| ORGANISATION | &quot;organisation&quot; |



