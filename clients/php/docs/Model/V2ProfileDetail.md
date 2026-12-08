# V2ProfileDetail

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** |  | [readonly]
**name** | **string** |  |
**description** | **string** |  |
**is_custom** | **bool** |  | [optional]
**subject_type** | **string** | * &#x60;candidate&#x60; - Candidate * &#x60;organisation&#x60; - Organisation  Known values: candidate, organisation. New values may be added; handle unknown values. | [optional]
**checks** | [**\Pescheck\Client\Model\V2ProfileCheckEntry[]**](V2ProfileCheckEntry.md) |  | [readonly]
**total_price** | [**\Pescheck\Client\Model\V2Money**](V2Money.md) |  | [readonly]
**supported_countries_of_work** | **string[]** |  | [readonly]
**supported_countries_of_residence** | **string[]** |  | [readonly]
**candidate_fields** | **object[]** |  | [readonly]
**creates_as_draft** | **bool** |  | [readonly]
**draft_reasons** | **string[]** |  | [readonly]
**created_at** | **\DateTime** |  | [readonly]
**updated_at** | **\DateTime** |  | [readonly]

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
