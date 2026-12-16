# V2ProfileUpdate

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**name** | **string** |  |
**description** | **string** |  | [optional] [default to '']
**subject_type** | **string** | Who the profile screens: candidate (people, the default) or organisation. An organisation profile holds only these checks: watchlist2check. It cannot change: left out or the same, the profile keeps it; another value is rejected.  * &#x60;candidate&#x60; - Candidate * &#x60;organisation&#x60; - Organisation | [optional]
**checks** | [**\Pescheck\Client\Model\V2ProfileUpdateCheck[]**](V2ProfileUpdateCheck.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
