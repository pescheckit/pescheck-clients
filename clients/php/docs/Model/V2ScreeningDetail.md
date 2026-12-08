# V2ScreeningDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [readonly]
**status** | **string** |  | [readonly]
**organisation** | [**\Pescheck\Client\Model\V2ScreeningDetailOrganisation**](V2ScreeningDetailOrganisation.md) |  |
**profile** | [**\Pescheck\Client\Model\V2ScreeningDetailOrganisation**](V2ScreeningDetailOrganisation.md) |  |
**subject_type** | **string** | * &#x60;candidate&#x60; - Candidate * &#x60;organisation&#x60; - Organisation  Known values: candidate, organisation. New values may be added; handle unknown values. | [readonly]
**candidate** | [**\Pescheck\Client\Model\V2Candidate**](V2Candidate.md) |  | [readonly]
**screened_organisation** | [**\Pescheck\Client\Model\V2ScreeningDetailScreenedOrganisation**](V2ScreeningDetailScreenedOrganisation.md) |  |
**checks** | [**\Pescheck\Client\Model\V2ScreeningCheckEntry[]**](V2ScreeningCheckEntry.md) |  | [readonly]
**screening_notes** | [**\Pescheck\Client\Model\V2ScreeningNote[]**](V2ScreeningNote.md) |  | [readonly]
**candidate_wizard_url** | **string** | Public wizard URL for the candidate. Null when no check needs candidate input. | [readonly]
**dashboard_url** | **string** | Dashboard URL for this screening. | [readonly]
**created_at** | **\DateTime** |  | [readonly]
**updated_at** | **\DateTime** |  | [readonly]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
