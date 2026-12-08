# V2ScreeningListItem

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [readonly]
**status** | **string** |  | [optional]
**organisation** | [**\Pescheck\Client\Model\V2ScreeningDetailOrganisation**](V2ScreeningDetailOrganisation.md) |  |
**profile** | [**\Pescheck\Client\Model\V2ScreeningDetailOrganisation**](V2ScreeningDetailOrganisation.md) |  |
**subject_type** | **string** | * &#x60;candidate&#x60; - Candidate * &#x60;organisation&#x60; - Organisation  Known values: candidate, organisation. New values may be added; handle unknown values. | [optional]
**candidate** | [**\Pescheck\Client\Model\V2Candidate**](V2Candidate.md) |  | [readonly]
**screened_organisation** | [**\Pescheck\Client\Model\V2ScreeningDetailScreenedOrganisation**](V2ScreeningDetailScreenedOrganisation.md) |  |
**checks** | [**\Pescheck\Client\Model\V2ScreeningCheckListItem[]**](V2ScreeningCheckListItem.md) |  | [readonly]
**candidate_wizard_url** | **string** |  | [readonly]
**dashboard_url** | **string** |  | [readonly]
**created_at** | **\DateTime** |  | [readonly]
**updated_at** | **\DateTime** |  | [readonly]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
