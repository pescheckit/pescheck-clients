

# V2ProfileDetail


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **UUID** |  |  [readonly] |
|**name** | **String** |  |  |
|**description** | **String** |  |  |
|**isCustom** | **Boolean** |  |  [optional] |
|**subjectType** | **String** | * &#x60;candidate&#x60; - Candidate * &#x60;organisation&#x60; - Organisation  Known values: candidate, organisation. New values may be added; handle unknown values. |  [optional] |
|**checks** | [**List&lt;V2ProfileCheckEntry&gt;**](V2ProfileCheckEntry.md) |  |  [readonly] |
|**totalPrice** | [**V2Money**](V2Money.md) |  |  [readonly] |
|**supportedCountriesOfWork** | **List&lt;String&gt;** |  |  [readonly] |
|**supportedCountriesOfResidence** | **List&lt;String&gt;** |  |  [readonly] |
|**candidateFields** | **List&lt;Object&gt;** |  |  [readonly] |
|**createsAsDraft** | **Boolean** |  |  [readonly] |
|**draftReasons** | **List&lt;String&gt;** |  |  [readonly] |
|**createdAt** | **OffsetDateTime** |  |  [readonly] |
|**updatedAt** | **OffsetDateTime** |  |  [readonly] |



