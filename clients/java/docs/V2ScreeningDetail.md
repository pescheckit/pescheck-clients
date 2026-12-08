

# V2ScreeningDetail


## Properties

| Name | Type | Description | Notes |
|------------ | ------------- | ------------- | -------------|
|**id** | **UUID** |  |  [readonly] |
|**status** | **String** |  |  [readonly] |
|**organisation** | [**V2ScreeningDetailOrganisation**](V2ScreeningDetailOrganisation.md) |  |  |
|**profile** | [**V2ScreeningDetailOrganisation**](V2ScreeningDetailOrganisation.md) |  |  |
|**subjectType** | **String** | * &#x60;candidate&#x60; - Candidate * &#x60;organisation&#x60; - Organisation  Known values: candidate, organisation. New values may be added; handle unknown values. |  [readonly] |
|**candidate** | [**V2Candidate**](V2Candidate.md) |  |  [readonly] |
|**screenedOrganisation** | [**V2ScreeningDetailScreenedOrganisation**](V2ScreeningDetailScreenedOrganisation.md) |  |  |
|**checks** | [**List&lt;V2ScreeningCheckEntry&gt;**](V2ScreeningCheckEntry.md) |  |  [readonly] |
|**screeningNotes** | [**List&lt;V2ScreeningNote&gt;**](V2ScreeningNote.md) |  |  [readonly] |
|**candidateWizardUrl** | **URI** | Public wizard URL for the candidate. Null when no check needs candidate input. |  [readonly] |
|**dashboardUrl** | **URI** | Dashboard URL for this screening. |  [readonly] |
|**createdAt** | **OffsetDateTime** |  |  [readonly] |
|**updatedAt** | **OffsetDateTime** |  |  [readonly] |



